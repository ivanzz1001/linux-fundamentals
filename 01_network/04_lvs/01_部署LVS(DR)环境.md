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
