# 部署LVS(FNat)环境

整体环境概览：

```text
角色              IP                          端口
──────────────────────────────────────────---────
LVS Director     192.168.17.99(bond0)      
LVS VIP          192.168.17.245(bond0别名)     80
Real Server 1    192.168.17.95                80
Real Server 2    192.168.17.96                80
Real Server 3    192.168.17.97                80
调度算法          WRR
转发模式          NAT（Masquerading）+ SNAT → FNAT
```

## 1. Director节点配置

### 1.1 加载内核模块

```bash
modprobe ip_vs
modprobe ip_vs_wrr
modprobe xt_ipvs

lsmod | grep ip_vs
# 预期: ip_vs, ip_vs_wrr, xt_ipvs 都已加载
```

### 1.2 系统参数配置

```bash
# 开启转发
sysctl -w net.ipv4.ip_forward=1

# 关闭反向路径过滤(hairpin NAT: 包进出同一接口)
sysctl -w net.ipv4.conf.all.rp_filter=0
sysctl -w net.ipv4.conf.bond0.rp_filter=0

# 允许对别名IP响应ARP
echo 0 > /proc/sys/net/ipv4/conf/all/arp_ignore
echo 0 > /proc/sys/net/ipv4/conf/all/arp_announce
echo 0 > /proc/sys/net/ipv4/conf/bond0/arp_ignore
echo 0 > /proc/sys/net/ipv4/conf/bond0/arp_announce
```

### 1.2.1 为何要开启net.ipv4.ip_forward?

`ip_forward`的主要作用是：开启 Linux 内核的 IPv4 数据包转发功能，让这台主机可以像路由器/网关一样，把收到的数据包转发给其他主机或网络。

> TIPS: net.ipv4.ip_forward 控制的是 Linux 内核标准的**三层路由**转发路径。

1）**具体含义**

Linux 默认`net.ipv4.ip_forward=0`：

- 主机只处理目的地址是本机的 IPv4 包；
- 收到目的地址不是本机的包时，通常丢弃；
- 不会在不同网卡之间转发流量。

设置为`1`后：

- 内核会根据路由表决定把数据包从哪个网卡转发出去；
- 这台机器可以作为网关、路由器、NAT 网关、VPN 节点、容器宿主机等；
- 常见于多网卡主机、软路由、`Docker/Kubernetes 节点`、`VPN`、负载均衡等场景。

2）**常见使用场景**

- **容器网络**

  `Docker bridge`、`Kubernetes Pod` 网络等通常需要节点开启 IP 转发，否则 Pod/容器跨网段通信可能失败。

- **多网卡主机共享上网 / NAT 网关**

  内网机器通过这台主机访问外网时，需要开启转发，并配合`iptables/nftables`做 NAT。

- **VPN / 隧道**

  `WireGuard`、`OpenVPN`等把流量从一个接口转发到另一个接口时通常需要。

- **软路由 / 路由器**

  Linux 主机作为路由器转发不同网段流量。

---

### 1.3 添加VIP

```bash
ip addr add 192.168.17.245/26 dev bond0

# 验证
ip addr show bond0 | grep "192.168.17.245"

# 发送免费ARP，让交换机/其他机器学习VIP的MAC
ping -c 3 -I bond0 192.168.17.245
```

**Tips:** 将VIP绑定到bond0网卡时，我们经常看到如下两种不同的写法
- `ip addr add 192.168.17.245/26 dev bond0`
- `ip addr add 192.168.17.245/32 dev bond0`
  
两者的主要区别在于: `/24`还会让 Linux 把`192.168.17.0/24`当作直连网段:
|      配置         |                                                               对路由的影响                                                          |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|192.168.17.245/32 | 只为`.245`添加本地路由。去`192.168.17.246`怎么走，由已有路由决定                                                                         |
|192.168.17.245/26 | 除了`.245`的本地路由，通常还会生成`192.168.17.0/24 dev bond0`直连路由。如果访问`.246`命中这条路由，Linux 会直接在 bond0 上 ARP 查询`.121`的 MAC|

放在这里LVS的场景，如果`bond0`网卡已有主机地址（比如`192.168.17.99`),网段的直连路由已经存在。这时给Director添加VIP `192.168.17.245/32`就足够了，发往VIP的请求仍然会进入`LOCAL_IN`

---

### 1.4 配置IPVS

```bash
# 清空
ipvsadm -C

# 虚拟服务
ipvsadm -A -t 192.168.17.245:80 -s wrr

# Real Server（-m = Masquerading = NAT 模式）
ipvsadm -a -t 192.168.17.245:80 -r 192.168.17.95:80 -m -w 1
ipvsadm -a -t 192.168.17.245:80 -r 192.168.17.96:80 -m -w 1
ipvsadm -a -t 192.168.17.245:80 -r 192.168.17.97:80 -m -w 1

# 查看
ipvsadm -L -n 
```
预期输出如下:
```text
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port         Forward Weight ActiveConn InActConn
TCP  192.168.17.245:80 wrr
  -> 192.168.17.95:80            Masq    1      0          0
  -> 192.168.17.96:80            Masq    1      0          0
  -> 192.168.17.97:80            Masq    1      0          0
```

### 1.5 配置 SNAT（FNAT 的关键）

```bash
# 方式一：精确匹配 IPVS 处理的包
sysctl -w net.ipv4.vs.conntrack=1
iptables -t nat -A POSTROUTING \
  -m ipvs --vaddr 192.168.17.245 --vport 80 \
  -j SNAT --to-source 192.168.17.99

# 方式二（备选）：如果 xt_ipvs 匹配不生效，用显式规则
iptables -t nat -A POSTROUTING -d 192.168.17.95 -p tcp --dport 80 -j SNAT --to-source 192.168.17.99
iptables -t nat -A POSTROUTING -d 192.168.17.96 -p tcp --dport 80 -j SNAT --to-source 192.168.17.99
iptables -t nat -A POSTROUTING -d 192.168.17.97 -p tcp --dport 80 -j SNAT --to-source 192.168.17.99

# 方式三(备选)
iptables -t nat -A POSTROUTING -j MASQUERADE                      // 不建议直接这样用
iptables -t nat -A POSTROUTING -s 192.168.17.0/26 -j MASQUERADE   // 仅对 /26 网段的流量做伪装（替换成你的真实内网段）

# 查看
iptables -t nat -L POSTROUTING -n -v
```

**SNAT 作用：** Real Server 收到的连接来源是 `192.168.17.99`（而非客户端 IP），因此回复会送回 LVS，再由 LVS 反向 NAT 给客户端。

## 2 RealServer节点配置

RealServer节点不需要进行特别的配置。

## 3. 测试验证

```bash
# 查看LVS连接统计
watch -n 1 'ipvsadm -Ln --stats'

# 查看当前连接表
ipvsadm -Lnc
```
