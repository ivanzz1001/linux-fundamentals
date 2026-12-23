# nftables的使用

>ps: 本文是结合https://netfilter.org/projects/nftables/index.html 和 AI(DeepSeek、ChatGPT)整理而来

`nftables`是Linux内核 Netfilter 子系统中最新一代的包分类与过滤框架，它被设计用来取代`iptables`、`ip6tables`、`arptables` 和 `ebtables` 这一套旧工具。自 Linux 内核 3.13 引入以来，它提供了更统一、更高效、更灵活的防火墙管理方式

## 1. 核心概念：表、链、规则

nftables 的配置围绕三个核心组件展开，理解它们就掌握了 nftables 的基本骨架。

### 1.1 表 (Table)

表是规则的逻辑容器，每个表都必须属于一个地址簇 (family)，这决定了它能处理哪种类型的流量。

|  地址簇     | 处理的流量类型                        |
|:-----------|:------------------------------------|
|`ip`        |仅 IPv4                              |
|`ip6`	     |仅 IPv6                              |
|`inet`	     |同时处理 IPv4 和 IPv6（双栈管理，最常用） |
|`arp`	     |ARP 协议数据包                         |
|`bridge`	   |桥接数据包                             |
|`netdev`	   |数据包进入网络设备后极早的阶段            |

例如：创建一个同时处理`IPv4`和`IPv6`的表

```bash
# nft add table inet my_filter
```

### 1.2 链(Chain)

链是表内规则的集合。nftables 的链分为两类：

- **基链 (Base Chain)**

  网络数据包的入口点，必须指定`type`、`hook` 和 `priority`三个关键参数。

  - type：链的功能类型，如 filter（过滤）、nat（地址转换）、route（路由）。
  - hook：数据包在哪个处理阶段进入此链——input（进入本机）、output（本机发出）、forward（转发）、prerouting（路由前）、postrouting（路由后）。
  - priority：数值越小，越先执行。同一 hook 上多个链按优先级排序执行。
  - policy：默认策略，所有规则都不匹配时的动作（accept 或 drop）。

- **常规链 (Regular Chain)**

  没有挂接到任何 hook，本身不处理流量，仅用于被基链通过 jump 指令调用来分组复用规则。

创建一个处理入站流量的过滤基链，默认策略为丢弃:

```bash
nft 'add chain inet my_filter input { type filter hook input priority 0; policy drop; }'
```
>说明: nft 语法中使用了`{}`和 `;` 等特殊字符，在 bash 中执行时务必用单引号包裹，避免 shell 解析干扰



### 1.3 3. 规则 (Rule)

规则是具体的`匹配条件 + 执行动作`，存在于**链**中。

```bash
nft add rule inet my_filter input tcp dport 22 accept
```

这条规则的匹配条件是 tcp dport 22（目标端口 22），动作是 accept（接受）。nftables 的匹配表达式可以组合协议、地址、端口、接口、连接状态等多种字段。

## 2. 常用命令速查

`nft`是管理 nftables 的唯一命令行工具:

|           操作        |	                        命令                        |
|----------------------|-----------------------------------------------------|
|查看当前完整规则集       |	`nft list ruleset`                                 |
|查看指定表              |	`nft list table inet my_filter`                    |
|列出某条链的规则（带句柄） |	`nft -a list chain inet my_filter input`           |
|添加规则	             |  `nft add rule inet my_filter input ...`            |
|在规则前插入	           |  `nft insert rule inet my_filter input ...`         |
|按句柄删除规则	         |  `nft delete rule inet my_filter input handle <句柄>`|
|清空某条链	             |  `nft flush chain inet my_filter input`             |
|删除整个表	             |  `nft delete table inet my_filter`                  |
|保存当前规则到文件	     |  `nft list ruleset > /etc/nftables.conf`            |
|从文件加载规则	         |  `nft -f /etc/nftables.conf`                        |

## 3. 与 iptables 的关键差异和优势

|      维度	    |                          iptables	                       |                    nftables                |
|---------------|----------------------------------------------------------|--------------------------------------------|
|工具统一性	      | 需要 iptables/ip6tables/arptables/ebtables 多套工具分别管理 | 单一`nft`命令管理所有协议                     |
|规则匹配数据结构  | 线性链表，规则越多性能越差	                                 |哈希表等高效结构，规则集庞大时优势显著            |
|IPv4/IPv6 管理	| 需要分别配置两套规则，难以保持一致	                           |inet 表一套规则同时覆盖双栈                     |
|规则更新	      | 修改规则通常需要重新加载整个规则集	                           |支持原子操作和批量更新，对运行中系统影响极小        |
|语法	          | 冗长、子命令繁多	                                           |声明式语法，更接近高级语言，可读性强               |
|集合/映射	      | 无原生支持，需要 ipset 等额外工具	                           |原生支持集合（Set）和映射（Map），匹配效率可达 O(1) |

此外，nftables 还支持`flowtables`（加速转发）、规则追踪调试等高级功能。

## 4. 实操举例

假设我们有一台物理主机: `10.142.80.17`

在该主机上部署有LVS(FNat)，对应的VIP是`10.142.80.245`。现在我们需要在同一台主机上部署一个Nginx，并将`VIP(LVS):80`无损的迁移到`Nginx:80`上。

1）**将新建TCP连接的流量迁移到Nginx 80, 老连接的流量走LVS 80**

- 构建迁移80端口流量的nft脚本

  下面是一份最小的`vip80-migrate.nft`。上面我们假设`VIP 10.142.80.245`绑定在`Bond0`网卡上，Bond0网卡的物理IP是`10.142.80.17`:
  >ps: steer集合是空的，因此刚加载时没有流量改道

  ```text
  table ip vip80_migrate {
      set steer {
          type ipv4_addr
          flags interval
      }
  
      chain prerouting {
          type nat hook prerouting priority -105; policy accept;
  
          iifname "bond0" ip daddr 10.142.80.245 tcp dport 80 \
              ip saddr @steer ct state new (ct status & confirmed) != confirmed \
              tcp flags & (fin | syn | rst | ack) == syn \
              counter dnat to 10.142.80.17:80
      }
  }
  ```

- 验证并加载脚本，将新建TCP连接的80端口流量迁移到Nginx

  ```bash
  sudo nft -c -f vip80-migrate.nft
  sudo nft -f vip80-migrate.nft

  //如下10.142.80.88是我们的验证机，看验证机通过VIP过来的http流量能否被nginx接管
  sudo nft 'add element ip vip80_migrate steer { 10.142.80.88 }'
  ```

   先验证旧长连接不断、旧握手重传仍然走LVS、新连接进Nginx 80（这依赖现网 NAT能正确保留旧握手的conntrack状态，通过看是否启用全局nf_conntrack: `lsmod | grep -i nf_conntrack`）。在验证通过之后，在一个批次里把来源扩大到全量：

  ```bash
  sudo nft -f - <<'NFT'
  flush set ip vip80_migrate steer
  add element ip vip80_migrate steer { 0.0.0.0/0 }
  NFT
  ```

  观察所有新建TCP连接的80端口流量都被迁移到了Nginx

2）**等待`LVS:80`端口的流量排空**

3）**撤销LVS**

4）**撤销流量steer，移除nftables中的相关迁移配置**

```bash
# 如下是撤销流量steer，并移除vip80_migtate

sudo nft flush set ip vip80_migrate steer
sudo nft delete table ip vip80_migrate
```
  


  
