# openbao单机部署实操

> 说明：本文基于https://bbs.csdn.net/weixin_32736961/article/details/100716912 及Deepseek AI整理而来

本文介绍一下openbao的单机部署，并向openbao存取秘钥。

## 1.环境准备与二进制安装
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
---

## 2. 初始化与解封的完整流程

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
 
### 2.2 碰到的问题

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

---

## 3. openbao的使用: 数据的读写

上面我们配置了`pebbledb`存储后，它的角色是作为 OpenBao 的底层物理存储引擎，负责将加密后的数据持久化到磁盘。而你日常的读写操作，并不是直接和`PebbleDB`交互，而是通过 OpenBao 提供的 `KV (Key-Value) Secrets Engine` 来进行。PebbleDB 对你的操作是透明的。

整个数据读写的流程，可以看作是 `认证` → `启用引擎` → `读写数据` 三步。

### 3.1 认证与环境准备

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
---
  
### 3.2 启用 KV Secrets Engine

OpenBao 默认可能没有为你准备好用于存储任意数据的 KV 引擎，需要手动启用。KV 引擎有两个版本，推荐使用 `v2`，因为它支持版本控制、元数据管理等更丰富的功能

**启用 KV v2 引擎（推荐）**：

在`OpenBao`中启用一个 Key/Value 类型的 Secrets Engine，并将其挂载到 `secret/`路径下，同时指定使用 v2 版本:

```bash
# bao secrets enable -version=2 -path=secret kv
# bao secrets list
```

执行成功会返回`Success! Enabled the kv secrets engine at: secret/`

> 提示：如果你希望使用更简单的 v1 版本（无版本控制），可以使用`bao secrets enable -version=1 -path=kv kv`。

下面解释一下命令`bao secrets enable -version=2 -path=secret kv`的含义:

|   片段	        |                 含义                       |
| ------------- | ----------------------------------------- |
|bao	          |OpenBao 的命令行客户端                        |
|secrets enable	|子命令：启用一个新的 secrets engine（秘密引擎）  |
|kv	            |要启用的引擎类型，即 Key/Value 键值存储引擎      |
|-version=2	    |指定 KV 引擎使用第 2 版                       |
|-path=secret	  |将这个引擎挂载到 secret/ 这个路径下             |

---

### 3.3 读写数据

引擎启用后，就可以使用`bao kv`命令族进行读写操作了。`-mount`参数用于指定你刚才启用的引擎路径（这里是 secret）

1） **写入数据 (Put)**

`bao kv put`命令用于创建或更新一个机密。你可以一次写入多个键值对:
```bash
# bao kv put -mount=secret myapp/database username=admin password=s3cr3t!
```
执行成功会返回类似`Success! Data written to: secret/data/myapp/database`的信息

> 说明：针对secret KV v2引擎，当写入数据时指定`-mount`，那么会在`mount path`和`secret path`之间自动添加上`/data/`
>
> 参看: https://openbao.org/docs/commands/kv/put/

2）**读取数据 (Get)**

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

### 3.4 补充
除了读写，bao kv 还支持 `list（列出键`）、`delete（删除最新版本）`、`undelete（撤销删除）`、`destroy（永久销毁特定版本）`等子命令，完整用法可以参考 `bao kv -h`。下面列出一些openbao常使用到的命令：

>说明: CLI 是最便捷的方式，OpenBao 同样提供了完整的 HTTP API 用于编程式读写。你可以使用 curl 等工具，在请求头中携带`X-Vault-Token: $BAO_TOKEN`来进行操作。


1）**列出当前 OpenBao 实例中所有已经启用的 Secrets Engine（秘密引擎），以及它们各自挂载的路径**
   
```bash
# bao secrets list
Path          Type         Accessor              Description
----          ----         --------              -----------
cubbyhole/    cubbyhole    cubbyhole_418071c1    per-token private secret storage
identity/     identity     identity_230a6762     identity store
secret/       kv           kv_796f79cf           n/a
sys/          system       system_2eaf27ac       system endpoints used for control, policy and debugging
```

2） **卸载（禁用）挂载在 ivan_secret/ 路径下的 Secrets Engine，并删除该引擎下的所有数据**

```bash
# bao secrets disable ivan_secret
```

3）**列出一个指定路径下的所有键名（Key Names）**

假设你的 KV v2 引擎挂载在`secret/`，且下面有一个应用目录`myapp/`。

- 方式一: 使用`-mount`（推荐，路径更清晰） 
```bash
# bao kv list -mount=secret myapp/database
```
- 方式二: 不使用`-mount`（组合路径）

```bash
# bao kv list secret/myapp/database
```

这里需要注意的一点是：只能“列目录”，不能“列文件”，该命令的输入必须是一个文件夹（目录）路径。如果你对一个具体的“键”（文件）执行 list，它不会返回任何值

4）**获取键值**

```bash
# bao kv get -mount=secret myapp/database/ 
======= Secret Path =======
secret/data/myapp/database

======= Metadata =======
Key                Value
---                -----
created_time       2026-12-03T12:00:14.662743161Z
custom_metadata    <nil>
deletion_time      n/a
destroyed          false
version            1

====== Data ======
Key         Value
---         -----
password    s3cr3t!
username    admin
```





   
