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
  


  
