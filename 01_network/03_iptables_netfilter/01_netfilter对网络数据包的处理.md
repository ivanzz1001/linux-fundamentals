# netfilter对网络数据包的处理

>说明：本文是结合https://www.frozentux.net/iptables-tutorial/iptables-tutorial.html 与Deepseek、ChatGPT等AI整理而来


## 1. Netfilter包处理路径

![network packet](https://raw.githubusercontent.com/ivanzz1001/linux-fundamentals/master/01_network/03_iptables_netfilter/assets/network-packet-process.png)

### 💡 TIPS

在`Frozentux`教程中有一张图显示` 在OUTPUT链和FORWARD链之后，POSTROUTING链之前 ` 有一次路由判决，但上面简化版的netfilter五链流程图，直接把`OUTPUT`、`FORWARD`连到`POSTROUTING`，省略中间的路由判决节点, 这会让很多人误以为转发流量只在`PREROUTING`做一次路由选择（而 Frozentux 这张图完整还原了 netfilter 内核的真实执行顺序，这也是它成为经典教程配图的核心原因）

但值得指出的是我们`不应把这一步理解成每个转发包都会无条件再查一次路由表`, Frozentux 这张图他想表达的真正含义是:
>
> 在`OUTPUT阶段`或`FORWARD阶段`可能会对数据包进行修改。如果这些修改会影响出口路由，就需要在`POSTROUTING`之前重新查路由，因为到`POSTROUTING`时出口接口已经选好了
>
> 参考:
> - Table 6-2. Source local host (our own machine): `Routing decision, since the previous mangle...`
> - Table 6-3. Forwarded packets: `This can be used for very specific needs, where we want to...`

---

## 2. Netfilter tables与chains

### 2.1 Netfilter中的5张表(table)

在`netfilter/iptables`框架中定义了5张标准表：

1. **filter 表（默认表）**

   这是 iptables 的默认表，主要用于数据包过滤，即决定是放行（ACCEPT）、丢弃（DROP）还是拒绝数据包。如果不指定`-t`参数，iptables 命令默认操作的就是 filter 表。它的内置链包括 INPUT（发往本机）、FORWARD（转发）和 OUTPUT（本机发出）。

1. **nat 表（网络地址转换）**

   当数据包创建新连接时，会查询 nat 表，用于实现网络地址转换（NAT），例如源地址转换（SNAT/MASQUERADE）和目的地址转换（DNAT/端口转发）。它的内置链包括 PREROUTING（到达时）、OUTPUT（本机发出前）和 POSTROUTING（发出前）

1. **mangle 表（数据包修改）**

   该表用于专门的数据包内容修改，可以改变数据包的 IP 头字段（如 TOS、TTL 等）或添加标记。由于功能特殊，它拥有的内置链最多，涵盖了 INPUT、FORWARD、OUTPUT、PREROUTING 和 POSTROUTING 五个链

1. **raw 表（连接跟踪豁免）**

   raw 表的主要作用是配置连接跟踪的豁免规则。它通常与 NOTRACK 目标配合使用，用于跳过某些数据包的 Netfilter 连接跟踪机制，以提升性能或满足特殊需求。

1. **security 表（强制访问控制）**

   该表用于强制访问控制（MAC） 类的网络规则，例如由 SELinux 等 Linux 安全模块实现的、通过 SECMARK 和 CONNSECMARK 目标启用的安全策略。它的内置链与 filter 表相同，包括 INPUT、FORWARD 和 OUTPUT，并且在 filter 表之后被调用

下面以表格的形式做一个简单总结：

|     表     |                              主要用途                                                       |
|------------|--------------------------------------------------------------------------------------------|
| `filter`   | 决定是否放行数据包。你看到的 `INPUT`、`FORWARD`、`OUTPUT` 规则和默认策略就在这里。                   |
| `nat`      | 改写地址或端口，例如 `DNAT`、`SNAT`、`MASQUERADE`。你给 LVS 加的 SNAT 在这张表的 `POSTROUTING` 链。 |
| `mangle`   | 修改包的字段或标记，例如设置 `MARK` 供策略路由使用，或设置 `DSCP`。                                  |
| `raw`      | 在连接跟踪之前处理包，例如用 `NOTRACK` 让特定流量跳过连接跟踪。                                      |
| `security` | 执行由 SELinux 等机制提供的强制访问控制，例如设置安全标记。                                          |



### 2.2 Netfilter中的5条链(chain)

`PREROUTING`、`INPUT`、`FORWARD`、`OUTPUT`、`POSTROUTING` 是包处理阶段。一张表可以在多个阶段有链。同一个阶段里，各表按下面的顺序处理。

| 阶段           |      何时经过         |                             主要处理顺序                              |
|---------------|----------------------|---------------------------------------------------------------------|
| `PREROUTING`  | 从网卡收包，路由判断前    | `raw` → 连接跟踪 → `mangle` → `nat`（DNAT 或撤销回包的 SNAT）          |
| `INPUT`       | 路由判定目的地是本机     | `mangle` → `filter` → `security` → `nat`（本机收包的源地址转换，较少用） |
| `FORWARD`     | 路由判定要经本机转发      | `mangle` → `filter` → `security`                                   |
| `OUTPUT`      | 本机生成的包走出站路径    | `raw` → 连接跟踪 → `mangle` → `nat`（DNAT）→ `filter` → `security`   |
| `POSTROUTING` | 已选出接口，即将从网卡发出 | `mangle` → `nat`（SNAT、MASQUERADE）                                |

---

## 3. 如何阅读系统中配置的iptables

比如我们有如下看起来很复杂的iptables配置:
```bash
# iptables -nvL 
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain FORWARD (policy DROP 28 packets, 1680 bytes)
 pkts bytes target     prot opt in     out     source               destination         
   40  3201 DOCKER-USER  all  --  *      *       0.0.0.0/0            0.0.0.0/0           
   28  1680 DOCKER-FORWARD  all  --  *      *       0.0.0.0/0            0.0.0.0/0           

Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain DOCKER (1 references)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 DROP       all  --  !docker0 docker0  0.0.0.0/0            0.0.0.0/0           

Chain DOCKER-BRIDGE (1 references)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 DOCKER     all  --  *      docker0  0.0.0.0/0            0.0.0.0/0           

Chain DOCKER-CT (1 references)
 pkts bytes target     prot opt in     out     source               destination         
    0     0 ACCEPT     all  --  *      docker0  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED

Chain DOCKER-FORWARD (1 references)
 pkts bytes target     prot opt in     out     source               destination         
   28  1680 DOCKER-CT  all  --  *      *       0.0.0.0/0            0.0.0.0/0           
   28  1680 DOCKER-INTERNAL  all  --  *      *       0.0.0.0/0            0.0.0.0/0           
   28  1680 DOCKER-BRIDGE  all  --  *      *       0.0.0.0/0            0.0.0.0/0           
    0     0 ACCEPT     all  --  docker0 *       0.0.0.0/0            0.0.0.0/0           

Chain DOCKER-INTERNAL (1 references)
 pkts bytes target     prot opt in     out     source               destination         

Chain DOCKER-USER (1 references)
 pkts bytes target     prot opt in     out     source               destination    
```
我们可以按如下的步骤进行阅读:

1. **确定一个包会走哪条链**

   阅读一份iptables规则时，先确定这个数据包会进哪条内置链，再从那条链的第一条规则往下看。

1. **进入一条链之后怎么读**

   每条规则都有匹配条件和命中后的动作。条件没满足就看下一条。比如命中`-j DOCKER-USER`这样的跳转，就进入子链，从头开始看。子链走到末尾或遇到 RETURN，就回到调用它的链，从跳转规则的下一条继续。命中 ACCEPT 或 DROP，就结束本次过滤判断。只有走到内置链末尾时，才应用表头的默认策略，例如 FORWARD (policy DROP)

--- 

## 4. 实操举例

假设我们有如下3台物理主机：

- 主机A: `10.142.80.17`
- 主机B: `10.106.46.11`
- 主机C: `10.106.46.13`

现要在`主机A`上搭建一个LVS(FNat)，对应的VIP是10.142.80.245, 转发端口是80，使得`主机B`可以通过这个LVS向`主机C`发送HTTP请求。 因此我们可以：

### 4.1 LVS(FNat)主机上配SNAT转换(步骤1）

1）**配置原因**

在 LVS FullNAT 模式下配置这条 SNAT 规则，核心原因在于：FullNAT 所需的“源地址转换”（SNAT）功能，并非由 IPVS 内核模块原生提供，而是需要借助`xt_ipvs`这个 iptables 匹配器来“外挂”实现。这条规则就是实现 FullNAT 中“Full”的关键。

- 🧩 **内核的局限：IPVS 原生只支持 DNAT**

  标准的 LVS-NAT 模式，IPVS 内核模块只负责目的地址转换（DNAT），将请求包的目的 IP 从 VIP 改为真实服务器（RS）的 IP。这意味着后端 RS 看到的请求来源仍然是真实客户端的 IP。

  这在某些网络环境下会带来限制，比如要求 LVS 和 RS 在同一 VLAN，或者 RS 的回程流量必须经过 LVS 作为网关。FullNAT 模式正是为了解决这些问题而设计的。

- 🎯 **FullNAT 的目标：同时转换源 IP 和目的 IP**

  FullNAT 模式要求 LVS 在转发请求时，不仅要修改目的 IP（DNAT），还要同时修改源 IP（SNAT），将其替换为 LVS 调度器自己的一个本地地址（Local Address）。

  这样做的好处是，后端 RS 收到的请求看起来都来自 LVS 这台机器，而不再是千差万别的真实客户端。RS 只需要将回程流量发回给 LVS 的这个本地地址即可，不再要求 LVS 和 RS 处于同一网段，也降低了对网络架构的依赖

2）**配置方法**

```bash
# sysctl -w net.ipv4.vs.conntrack=1
# iptables -t nat -A POSTROUTING \
  -m ipvs --vaddr 10.142.80.245 --vport 80 \
  -j SNAT --to-source 10.142.80.17
```

### 4.2 设置LVS(FNat)主机上FORWARD防火墙

在上面`如何阅读系统中配置的iptables`一节中，我们看到LVS(FNat)回程流量在`FORWARD`链那里的默认策略是drop，因此我们需要设置一条规则让其通过：

```bash
# iptables -I DOCKER-USER 1 -i bond0 -o bond0 -p tcp \
  -m conntrack --ctstate ESTABLISHED --ctdir REPLY \
  --ctorigsrc 10.106.46.11 --ctorigdst 10.142.80.245 --ctorigdstport 80 \
  -j ACCEPT
```
各参数含义:

|            参数                                |                                              含义                                  |
|:----------------------------------------------|:----------------------------------------------------------------------------------|
|`-I DOCKER-USER 1`                             | 插到`DOCKER-USER`链的第一条，`FORWARD`会先跳到这个链，匹配的包因此能在落入默认`DROP`前被放行 |
|`-i bond0 -o bond0`                            | 回包从`bond0`进入，路由查找后也从`bond0`发出。同一接口进出仍然是三层转发                    |
|`-p tcp`                                       | 只匹配TCP包                                                                         |
|`-m conntrack --ctstate ESTABLISHED`           | 用连接跟踪记录识别已经看到双向报文的连接。第一个有效的`SYN-ACK`就能匹配。                    |
|`--ctdir REPLY`                                | 只匹配这条连接的回包方向，也就是后端到客户端                                              |
|`--ctorigsrc 10.105.46.11`                     | 连接最初由`10.105.46.11`发起                                                         |
|`--ctorigdst 10.142.80.245 --ctorigdstport 80` | 连接最初访问的是 VIP `10.142.80.245:80`                                              |
|`-j ACCEPT`                                    | 上述条件全部满足时，允许该包通过防火墙                                                   |









