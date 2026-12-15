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

1）**加载内核模块**

```bash
modprobe ip_vs
modprobe ip_vs_wrr
modprobe xt_ipvs

lsmod | grep ip_vs
# 预期: ip_vs, ip_vs_wrr, xt_ipvs 都已加载
```

2）**系统参数**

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
