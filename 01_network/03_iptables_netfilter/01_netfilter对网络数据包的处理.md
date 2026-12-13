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

