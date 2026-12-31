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

####
#### 1.2.1 🎯 核心原因：IPVS 的 DR 转发路径绕过了 ip_forward
net.ipv4.ip_forward 控制的是 Linux 内核标准的三层路由转发路径。当一个数据包的目的 IP 不是本机时，内核会检查这个开关，决定是否根据路由表将其从另一个网卡转发出去。

然而，LVS 的核心组件 IPVS（IP Virtual Server） 在处理 DR 模式的流量时，走的是另一条“捷径”：

在数据链路层（L2）完成转发：DR 模式的核心是修改数据帧的目标 MAC 地址，将其直接改为某台 RealServer 的 MAC 地址，然后从 Director 的网卡发出。这个过程在二层就完成了，不需要经过三层 IP 层的路由决策。

不调用 ip_forward：正因如此，IPVS 在处理 DR 流量时，代码层面根本不会调用内核的 ip_forward 函数。LVS 社区的开发者邮件列表早已确认了这一点：“IPVS does not call ip_forward for DR method”。

所以，Director 在 DR 模式下扮演的角色更接近于一个智能的二层交换机，而不是一个三层路由器。它只负责根据负载均衡算法改写 MAC 地址，因此不依赖控制三层路由的 ip_forward 开关。
