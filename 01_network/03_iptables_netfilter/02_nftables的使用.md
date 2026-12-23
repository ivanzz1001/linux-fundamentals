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

## 2. 实操举例

假设我们有一台物理主机A(10.142.80.17)
