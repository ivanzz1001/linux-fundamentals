# netfilter对网络数据包的处理

>说明：本文是结合https://www.frozentux.net/iptables-tutorial/iptables-tutorial.html 与Deepseek、ChatGPT等AI整理而来


## 1. Netfilter包处理路径

```mermaid
flowchart LR
    A["网卡收到包"] --> B["PREROUTING"]
    B --> C{"路由判断"}
    C -->|目的地是本机| D["INPUT"]
    D --> E["交给本机处理"]
    C -->|目的地在其他主机| F["FORWARD"]
    G["本机进程发包"] --> H["OUTPUT"]
    F --> I["POSTROUTING"]
    H --> I
    I --> J["从网卡发出"]
```
