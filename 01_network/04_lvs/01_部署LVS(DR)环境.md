# 部署LVS(DR)环境

磁盘环境概览:

```text
角色              IP                          端口
──────────────────────────────────────────---────
LVS Director     192.168.17.99(bond0)      
LVS VIP          192.168.17.245(bond0别名)     80
Real Server 1    192.168.17.95                80
Real Server 2    192.168.17.96                80
Real Server 3    192.168.17.97                80
调度算法          WRR
```

## 1. Director节点配置

### 1.1 安装 ipvsadm

```bash
# Director 上执行
yum install -y ipvsadm                # CentOS/RHEL 7
# 或
dnf install -y ipvsadm                # CentOS/RHEL 8+/Fedora
# 或
apt-get install -y ipvsadm            # Debian/Ubuntu
```

### 1.2 开启IP转发(非必须)

```bash
sysctl -w net.ipv4.ip_forward=1

sysctl net.ipv4.ip_forward
```

DR模式在原理上确实不依赖`net.ipv4.ip_forward`这个开关，但是我们一般还是会启用`ip_forward`。

#### 1.2.1 🎯 不开启ip_forward也能工作的核心原因: IPVS 的 DR 转发路径绕过了 ip_forward

`net.ipv4.ip_forward`控制的是 Linux 内核标准的三层路由转发路径。当一个数据包的目的 IP 不是本机时，内核会检查这个开关，决定是否根据路由表将其从另一个网卡转发出去。

然而，LVS 的核心组件 IPVS（IP Virtual Server） 在处理 DR 模式的流量时，走的是另一条“捷径”：

1. **在数据链路层（L2）完成转发**

   DR 模式的核心是修改数据帧的目标 MAC 地址，将其直接改为某台 RealServer 的 MAC 地址，然后从 Director 的网卡发出。这个过程在二层就完成了，不需要经过三层 IP 层的路由决策。

   > TIPS: IPVS（IP Virtual Server）在数据包进入标准IP路由决策之前，就通过内核的Netfilter钩子机制将其“劫持”，并直接送入了二层发送路径。
   
1. **不调用 ip_forward**

   正因如此，IPVS 在处理 DR 流量时，代码层面根本不会调用内核的`ip_forward`函数。LVS 社区的开发者邮件列表早已确认了这一点：“IPVS does not call ip_forward for DR method”。

所以，Director 在 DR 模式下扮演的角色更接近于一个智能的二层交换机，而不是一个三层路由器。它只负责根据负载均衡算法改写 MAC 地址，因此不依赖控制三层路由的 ip_forward 开关。

#### 1.2.2 📜 为什么“开启 ip_forward”会成为常见建议？

既然不依赖，为什么 Red Hat 等官方文档会明确要求开启 ip_forward=1 呢？这主要源于几个实践层面的考量：

1. **通用性与安全性**

   官方文档倾向于提供一套适用于所有 LVS 模式（NAT/TUN/DR）的“最大公约数”配置。NAT 模式必须开启 ip_forward，为了文档的统一和避免用户混淆，DR 模式也被要求一并开启。这是一种“宁可多开，不可漏开”的保守策略。

1. **历史与补丁差异**

   在非常早期的内核版本或特定的 LVS 补丁中，数据包的处理路径可能与现代标准内核略有不同。开启 ip_forward 可以避免因实现细节差异导致的潜在问题。

1. **复杂的网络拓扑**

   在极少数非标准的 DR 拓扑中（例如 Director 需要兼做网关，或存在跨网段的复杂路由），开启 ip_forward 可能是确保流量可达的保险措施。但对于标准的“Director 与 RealServer 在同一网段”的 DR 部署，这并非必需。

### 1.3 添加VIP并绑定当网卡bond0

```bash
ip addr add 192.168.17.245/32 dev bond0

# 验证
ip addr show bond0 | grep "192.168.17.245"

# 发送免费ARP，让交换机/其他机器学习VIP的MAC
ping -c 3 -I bond0 192.168.17.245
```

### 1.4 配置转发规则

```bash
# Director 上执行
# 1. 创建虚拟服务（VIP + 端口）
ipvsadm -A -t 192.168.17.245:80 -s wrr

# 2. 添加 RealServer（-g 表示 DR 模式，-w 设置权重）
ipvsadm -a -t 192.168.17.245:80 -r 192.168.17.95:80 -g -w 1
ipvsadm -a -t 192.168.17.245:80 -r 192.168.17.96:80 -g -w 1
ipvsadm -a -t 192.168.17.245:80 -r 192.168.17.97:80 -g -w 1

# 3. 查看
ipvsadm -L -n
```
预期输出：

```text
IP Virtual Server version 1.2.1 (size=4096)
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
 TCP  192.168.17.245:80 wrr
   -> 192.168.17.95:80              Route   1      0          0
   -> 192.168.17.96:80              Route   1      0          0
   -> 192.168.17.97:80              Route   1      0          0
```


## 2. RealServer配置(3台)

### 2.1 配置 ARP 抑制参数

```bash
# 3 台 RealServer 都执行

cat >> /etc/sysctl.conf << 'EOF'
# LVS DR - ARP 抑制
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.all.arp_announce = 2
net.ipv4.conf.lo.arp_ignore = 1
net.ipv4.conf.lo.arp_announce = 2
EOF

sysctl -p

# 验证
sysctl net.ipv4.conf.all.arp_ignore
sysctl net.ipv4.conf.all.arp_announce
```

**参数说明**：
- `arp_ignore = 1`：只响应目标 IP 是入接口本地地址的 ARP 请求
- `arp_announce = 2`：始终使用最佳本地地址进行 ARP 通告


### 2.2 在 lo 接口绑定 VIP

```bash
# 3 台 RealServer 都执行
ip addr 192.168.17.245/32 dev lo

# 验证
ip addr show lo | grep 192.168.17.245
```

> **原理**：将 VIP 以 `/32` 掩码绑定到 lo 接口，配合 ARP 抑制，RealServer 可以处理发往 VIP 的包但不会对外通告 VIP。
  
### 2.3 (可选）添加回环路由
确保发往 VIP 的本地流量走 lo 接口：
```bash
# 3 台 RealServer 都执行
ip route add 192.168.17.245/32 dev lo
```


## 3. 验证与测试

### 3.1 从 Director 检查连接
```bash
# Director 上执行
# 查看 LVS 连接统计
watch -n 1 'ipvsadm -Ln --stats'

# 查看当前连接表
ipvsadm -Lnc
```

### 3.2 ARP 验证
确认只有 Director 响应 VIP 的 ARP 请求：

```bash
# 从同网段其他机器执行
arping -I bond0 192.168.17.245
# 应该只有 Director 的 MAC 地址回复，RealServer 不应回复

# 或者检查各机器的 ARP 表
arp -a | grep 192.168.17.245
# 应该指向 Director 的 MAC 地址
```
