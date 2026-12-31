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


### 1.4 配置IPVS

```bash

```
