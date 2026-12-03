# openbao秘钥管理

> 说明：本文基于https://bbs.csdn.net/weixin_32736961/article/details/100716912 及Deepseek AI整理而来

OpenBao 是一个基于身份的开源机密信息与加密管理系统，它是 HashiCorp Vault 的社区分支，旨在提供一种安全、可审计的方式来集中管理密码、API 密钥、证书等敏感数据。其工作原理的核心是**建立一个以“加密屏障（Barrier）”和“密封/解封（Seal/Unseal）”机制为基石，围绕令牌（Token）和策略（Policy）进行严格访问控制的系统**。\

## 1. openbao的相关原理

### 1.1 核心安全模型：屏障（Barrier）与密封/解封机制

OpenBao 安全模型的起点是一个关键设计：**它不信任自己的存储后端**。所有数据在写入磁盘（存储后端）之前都会被加密，这层加密逻辑被称为**屏障（Barrier）**。

- **密钥层级**：OpenBao 在初始化时会生成一个`加密密钥（Encryption Key）`，用于加密所有数据。这个加密密钥本身又受到`根密钥（Root Key）`的保护。而根密钥则以加密形式与数据存储在一起，解锁它需要`解封密钥（Unseal Key）`。

- **密封（Sealed）状态**：服务器启动时处于**密封**状态。此时，尽管它能连接到存储，但无法解密任何数据，因此几乎无法进行任何操作。

- **解封（Unseal）过程**：为了让 OpenBao 开始工作，必须提供解封密钥。默认情况下，OpenBao 使用` Shamir 秘密共享算法`，将解封密钥拆分成多个“密钥分片”（Key Shares）。必须集齐预设数量的分片（达到“阈值”），才能重建解封密钥，进而解密根密钥、获取加密密钥，最终解密存储中的数据，使系统进入解封（Unsealed）状态。例如，一个常见的配置是将密钥分为5份，阈值设为3，意味着需要至少3个分片才能解封。

- **自动解封**：在生产环境中，也可以通过配置受信任的云 KMS（密钥管理服务）或 HSM（硬件安全模块）来实现自动解封，避免手动输入分片，提升安全性和可用性。

### 1.2 核心工作流程：认证、授权与访问
当 OpenBao 处于解封状态后，客户端（用户、应用程序或机器）的每一次请求都遵循一个清晰的流程：

1. **认证（Authenticate）**

   客户端首先需要向一个已配置的`认证方法`（Auth Method） 证明自己的身份。OpenBao 支持多种认证方式，如用户名/密码、Kubernetes Service Account、GitHub、LDAP、AppRole 等。认证成功后，OpenBao 会颁发一个令牌（Token）。

1. **验证（Validation）（可选）**

   对于某些认证方法，OpenBao 会进一步通过第三方可信源（如 GitHub、LDAP 目录服务）来验证客户端的凭据。

1. **授权（Authorize）**

   获得令牌后，OpenBao 会将与该令牌（或客户端身份）关联的策略（Policy） 与请求进行匹配。策略是一组基于路径的 ACL（访问控制列表）规则，精确定义了该身份可以访问哪些 API 路径以及可以执行哪些操作（如读、写、删除）。

1. **访问（Access）**

   如果策略允许，OpenBao 便会执行请求的操作，例如返回一个存储的机密信息、动态生成一个数据库凭证，或使用加密服务。客户端在后续操作中均可使用其令牌进行访问。

### 1.3 关键功能组件
OpenBao 的功能通过一系列可插拔的组件来实现，这些组件的配置本身也作为敏感数据被加密存储在屏障之内。

1. **机密引擎（Secrets Engines）**

   这是存储、生成或加密数据的插件化组件。常见的引擎包括：

   - KV（键值）引擎：用于安全地存储静态的键值对，如密码、API Key。
   - Database 引擎：按需动态生成数据库凭证，这些凭证具有较短的生命周期，能显著降低静态凭证泄露的风险。
   - PKI（公钥基础设施）引擎：充当内部证书颁发机构（CA），用于签发和管理 X.509 证书。
   - Transit 引擎：提供“加密即服务”（Encryption as a Service），让应用程序可以在不接触加密密钥本身的情况下，对数据进行加密、解密或签名。

1. **认证方法（Auth Methods）**

   负责验证客户端身份并颁发令牌，是访问控制的入口。

1. **存储后端（Storage Backend）**

   负责持久化加密后的数据。它可以是外部数据库（如 PostgreSQL、Consul），也可以是 OpenBao 内置的集成存储（Integrated Storage）。

1. **审计设备（Audit Devices）**

   记录所有经过认证的请求和响应的详细日志，提供完整的审计追踪，这对于合规和安全取证至关重要。

### 1.4 高可用与集群架构（基于 Raft）

对于生产环境，OpenBao 支持高可用（HA）部署。其内置的集成存储使用 Raft 共识算法来在多个节点之间复制数据，以保证一致性。

在一个 Raft 集群中：

- 节点会选举出一个领导者（Leader），该节点同时也是 OpenBao 的活跃节点（Active Node），负责处理所有读写请求和管理日志复制。

- 其他节点作为跟随者（Follower），同时充当 OpenBao 的待命节点（Standby Nodes）。它们会从领导者那里复制日志，并在领导者失效时，通过选举机制产生新的领导者来接替工作，从而实现故障自动转移。

- 为了保持集群可用，Raft 要求任何决策都需要获得法定人数（Quorum） 的同意，即超过半数的节点在线。例如，一个5节点的集群可以容忍2个节点失效。

### 1.5 总结

OpenBao 的工作原理可以概括为：通过屏障加密确保静态数据安全，通过密封/解封机制控制系统的启动与数据解密，再以令牌和策略为中心，串联起认证、授权、访问的完整流程，最终通过可插拔的机密引擎和认证方法来提供多样化的安全服务，并借助Raft 共识协议实现生产级的高可用性。

---

## 2. 单机部署实操：从安装到第一次取密钥

### 2.1 环境准备与二进制安装
我习惯用二进制方式部署，比容器更直观，排查问题也方便。我们到发布页面 https://github.com/openbao/openbao/releases 当前最新的`v2.7.3`来进行安装:

```bash
# wget https://github.com/openbao/openbao/releases/download/v2.7.3/openbao_2.7.3_linux_amd64.tar.gz
# mkdir -p openbao-2.7.3
# tar -zxvf openbao_2.7.3_linux_amd64.tar.gz -C openbao-2.7.3/
# tree openbao-2.7.3/
openbao-2.7.3/
├── bao
├── CHANGELOG.md
├── LICENSE
└── README.md

0 directories, 4 files
```
接着将二进制`openbao-2.7.3/bao`复制到/usr/bin目录:

```bash
# cp openbao-2.7.3/bao /usr/bin/
# bao --version
OpenBao v2.7.3 (0439ef5812538733afb277b4445a54706edc1db7), committed 2026-11-19T20:06:41Z
```

装完之后先别急着启动，写一个最小配置文件。开发模式虽然方便，但数据存在内存里，重启就没了，只适合做实验。生产配置长这样(`/etc/openbao/config.hcl`):

```text
storage "pebbledb" {
  path = "/opt/openbao/data/pebbledb"
}
 
listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = true                    # 仅内网测试用，生产必须上 TLS
}
 
api_addr = "http://127.0.0.1:8200"
```

### 2.2 初始化与解封的完整流程

配置文件就绪后，启动服务，然后初始化：

```bash
bao server -config=/etc/openbao/config.hcl &

# 初始化，指定 5 份碎片、3 份可解封
bao operator init -key-shares=5 -key-threshold=3
```

初始化会输出 `5个 Unseal Key` 和 `1个 Initial Root Token`。这几行输出务必立刻抄到安全的地方，页面刷新就再也看不到了。我一般会打印出来锁进保险柜，或者录入密码管理器。

接着用其中任意 3 个碎片解封：

```bash
# bao operator unseal
Unseal Key (will be hidden): <这里输入第1个碎片>

# bao operator unseal
Unseal Key (will be hidden): <这里输入第2个碎片>

# # bao operator unseal
Unseal Key (will be hidden): <这里输入第3个碎片>
2026-12-03T12:38:11.588+0800 [INFO]  core.cluster-listener.tcp: starting listener: listener_address=127.0.0.1:8201
2026-12-03T12:38:11.589+0800 [INFO]  core.cluster-listener: serving cluster requests: cluster_listen_address=127.0.0.1:8201
2026-12-03T12:38:11.592+0800 [INFO]  core: post-unseal setup starting
2026-12-03T12:38:11.592+0800 [INFO]  core: loaded wrapping token key
2026-12-03T12:38:11.592+0800 [INFO]  core: successfully setup plugin catalog: plugin-directory=""
2026-12-03T12:38:11.593+0800 [INFO]  core: reading transactional mount table
2026-12-03T12:38:11.593+0800 [INFO]  core: successfully mounted: type=system version="v2.7.3+builtin.bao" path=sys/ namespace="ID: root. Path: "
2026-12-03T12:38:11.593+0800 [INFO]  core: successfully mounted: type=identity version="v2.7.3+builtin.bao" path=identity/ namespace="ID: root. Path: "
2026-12-03T12:38:11.593+0800 [INFO]  core: successfully mounted: type=cubbyhole version="v2.7.3+builtin.bao" path=cubbyhole/ namespace="ID: root. Path: "
2026-12-03T12:38:11.594+0800 [INFO]  core: reading transactional auth mount table
2026-12-03T12:38:11.594+0800 [INFO]  core: successfully mounted: type=token version="v2.7.3+builtin.bao" path=token/ namespace="ID: root. Path: "
2026-12-03T12:38:11.594+0800 [INFO]  rollback: Starting the rollback manager with 256 workers
2026-12-03T12:38:11.594+0800 [INFO]  rollback: starting rollback manager
2026-12-03T12:38:11.594+0800 [INFO]  core: restoring leases
2026-12-03T12:38:11.595+0800 [INFO]  core: entities restored
2026-12-03T12:38:11.595+0800 [INFO]  core: groups restored
2026-12-03T12:38:11.595+0800 [INFO]  core: usage gauge collection is disabled
2026-12-03T12:38:11.595+0800 [INFO]  expiration: lease restore complete
2026-12-03T12:38:11.595+0800 [INFO]  core: post-unseal setup complete
2026-12-03T12:38:11.595+0800 [INFO]  core: vault is unsealed
Key             Value
---             -----
Seal Type       shamir
Initialized     true
Sealed          false
Total Shares    5
Threshold       3
Version         2.7.3
Commit Date     2026-11-19T20:06:41Z
Storage Type    pebbledb
Cluster Name    vault-cluster-7aceb856
Cluster ID      9b0bed32-0e12-f5a9-5c49-683cfc6e49c3
HA Enabled      false

# bao status          
```
解封完成后用`Root Token`登录，第一件事是把`Root Token`收起来，创建日常用的管理令牌。`Root Token`权限太大，长期使用风险极高。
 
#### 2.2.1 碰到的问题

上面由于我们内网测试启用了tls_disable，因此在运行`bao operator`时可能出现如下错误
```text
# bao operator init -key-shares=5 -key-threshold=3
Get "https://127.0.0.1:8200/v1/sys/seal-status": http: server gave HTTP response to HTTPS client
```
解决的办法:

- **方式一：设置环境变量（推荐）**

  这是最直接的方法。通过设置`BAO_ADDR`环境变量，让 CLI 在本次会话中默认使用 HTTP 地址。OpenBao 兼容 Vault 的变量，但优先使用`BAO_ADDR`

  ```text
  export BAO_ADDR='http://127.0.0.1:8200'
  bao operator init -key-shares=5 -key-threshold=3
  ```
  >ps: 也可以使用兼容的`VAULT_ADDR`环境变量，效果相同。

- **方式二：使用 -address 参数**

  如果你不想修改环境变量，可以在每次执行命令时，通过`-address`参数临时指定地址:

  ```bash
  # bao operator init -address='http://127.0.0.1:8200' -key-shares=5 -key-threshold=3
  ```

- **方式三：持久化配置**

  为了让后续操作更方便，建议将`export BAO_ADDR='http://127.0.0.1:8200'`这行命令添加到你的 shell 配置文件（如 `~/.bashrc`）中，这样每次登录都会自动生效。

### 2.3 openbao的使用: 数据的读写

上面我们配置了`pebbledb`存储后，它的角色是作为 OpenBao 的底层物理存储引擎，负责将加密后的数据持久化到磁盘。而你日常的读写操作，并不是直接和`PebbleDB`交互，而是通过 OpenBao 提供的 `KV (Key-Value) Secrets Engine` 来进行。PebbleDB 对你的操作是透明的。

整个数据读写的流程，可以看作是 `认证` → `启用引擎` → `读写数据` 三步。

#### 2.3.1 认证与环境准备

在进行任何操作前，你需要确保 CLI 知道如何连接到服务器，并且你已经通过认证.

- **设置服务器地址**

  确保你的 BAO_ADDR 环境变量已正确设置为 HTTP 地址
  ```bash
  # export BAO_ADDR='http://127.0.0.1:8200'
  ```

- **登录获取 Token**

  使用你之前`bao operator init`生成的 Root Token 进行登录。为了安全，建议将其存入环境变量，避免在命令中明文暴露
  ```bash
  # export BAO_TOKEN='<你的RootToken>'
  # bao login <你的RootToken>
  ```
   
#### 2.3.2 启用 KV Secrets Engine

OpenBao 默认可能没有为你准备好用于存储任意数据的 KV 引擎，需要手动启用。KV 引擎有两个版本，推荐使用 `v2`，因为它支持版本控制、元数据管理等更丰富的功能

**启用 KV v2 引擎（推荐）**：

这会在`secret/`路径下挂载一个 v2 版本的 KV 引擎。

```bash
# bao secrets enable -version=2 -path=secret kv
```

执行成功会返回`Success! Enabled the kv secrets engine at: secret/`

> 提示：如果你希望使用更简单的 v1 版本（无版本控制），可以使用`bao secrets enable -version=1 -path=kv kv`。
   
3）**读写数据**

引擎启用后，就可以使用`bao kv`命令族进行读写操作了。`-mount`参数用于指定你刚才启用的引擎路径（这里是 secret）

- **写入数据 (Put)**

  `bao kv put`命令用于创建或更新一个机密。你可以一次写入多个键值对:

  ```bash
  # bao kv put -mount=secret myapp/database username=admin password=s3cr3t!
  ```

  执行成功会返回类似`Success! Data written to: secret/data/myapp/database`的信息

- **读取数据 (Get)**

  `bao kv get`命令用于读取指定路径下的机密:

  ```bash
  # bao kv get -mount=secret myapp/database
  ```

  输出会以表格形式展示你写入的`username`和`password`值。对于 KV v2，还会显示版本、创建时间等元数据。

下面我们再介绍一下其他读取技巧：

- 只获取特定字段：使用`-field`参数可以只输出某个键的值，非常适合脚本调用

  ```bash
  # bao kv get -mount=secret -field=password myapp/database
  ```

  这会直接输出`s3cr3t!`，没有多余信息

- 获取特定版本（仅 KV v2）

  ```bash
  # bao kv get -mount=secret -version=1 myapp/database
  ```
