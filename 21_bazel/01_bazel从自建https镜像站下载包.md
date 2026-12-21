# bazel从自建https镜像站下载包

现在很多项目都是在dev container中进行开发，然后通过bazel来进行构建的。但是可能会遇到dev container所在宿主机访问不了外网的情况，因此这里简单介绍一下如何自建进行下载站，并让bazel从自建站下载。

假设我们的环境是：

- 宿主机IP: 192.168.1.10
- dev container运行于宿主机上，在bazel的workspace.bzl中有如下

  ```text
  http_file(
    name="com_mytest_1_0_0"
    url="https://pkg.targetwebsite.com/repository/infra-raw/mytest-1.0.0-linux-amd64.tar.gz"
    sha256="266dbe57f912ba0e238fa91d7c0b83a17ce457756ca958b496cd5ccd2a55f32f"
    downloaded_file_path="mytest-1.0.0-linux-amd64.tar.gz"
  )
  ```

## 1. 自建镜像下载站

### 1.1 自建https镜像下载站

1）**创建https自签名证书**

```bash
# pwd
/home/workspace/proxy

# openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout server.key -out server.crt -days 825 \
  -subj "/CN=pkg.targetwebsite.com" \
  -addext "subjectAltName=DNS:pkg.targetwebsite.com" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,digitalSignature,keyEncipherment"
```

2）**创建https server服务**

`https_server.py`脚本:
```text
import http.server
import ssl

server_address = ('0.0.0.0', 443)
httpd = http.server.HTTPServer(server_address, http.server.SimpleHTTPRequestHandler)

context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
context.load_cert_chain(certfile='server.crt', keyfile='server.key')

httpd.socket = context.wrap_socket(httpd.socket, server_side=True)

print('HTTPS 服务已启动: https://0.0.0.0:443')
httpd.serve_forever()
```
将从外部下载的`mytest-1.0.0-linux-amd64.tar.gz`放置到/home/workspace/proxy/repository/infra-raw/mytest-1.0.0-linux-amd64.tar.gz目录.

3）**修改宿主机hosts文件**

```text
192.168.1.10 pkg.targetwebsite.com
```

4）**用wget验证能否正常下载**

```bash
# wget -e use_proxy=no --no-check-certificate https://pkg.targetwebsite.com/repository/infra-raw/mytest-1.0.0-linux-amd64.tar.gz
```


### 1.2 补充: 自建http镜像下载站

1）**创建http server服务**
   
```bash
# pwd
/home/workspace/proxy

# python3 -m http.server 80
  ```

将从外部下载的`mytest-1.0.0-linux-amd64.tar.gz`放置到/home/workspace/proxy/repository/infra-raw/mytest-1.0.0-linux-amd64.tar.gz目录.

2）**修改宿主机hosts文件**

```text
192.168.1.10 pkg.targetwebsite.com
```

3）**用wget验证能否正常下载**

```bash
# wget http://pkg.targetwebsite.com/repository/infra-raw/mytest-1.0.0-linux-amd64.tar.gz
```

## 2. 支持bazel从dev container中使用https从自建镜像站下载

1）**修改dev container的hosts**

```
192.168.1.10 pkg.targetwebsite.com
```

2）**将自签名证书拷贝到dev container**

将上面生成的`server.crt`拷贝到容器,例如放在`/tmp/server.crt`。

3）**验证dev container中的证书与自建https server提供的证书指纹一致**

- 确保https server已经运行

  ```bash
  # sudo python3 ./https_server.py
  ```

- 校验指纹是否一致

  ```bash
  # bazel_keytool="$(bazel info java-home)/bin/keytool"
  # "$bazel_keytool" -printcert -file /tmp/server.crt
  # "$bazel_keytool" -printcert -sslserver pkg.targetwebsite.com:443
  ```
4）**将证书导入`javax.net.ssl.trustStore`指向的信任库**

```bash
# bazel_keytool="$(bazel info java-home)/bin/keytool"
# sudo "$bazel_keytool" -importcert \
  -alias pkg-targetwebsite-com \
  -file /tmp/server.crt \
  -keystore /etc/ssl/certs/java/cacerts \
  -storepass changeit
```

上面`/etc/ssl/certs/java/cacerts`为`javax.net.ssl.trustStore`指向的信任库位置，一般会在`.bazelrc`中启动host jvm时指定。

5）**重启bazel**

Bazel 采用客户端/服务器架构，你每次运行的 bazel 命令只是一个短生命周期的客户端，它会连接到一个后台长期运行的服务器进程来完成实际的构建工作。我们做完上述修改后最好`重启`一次，以使得在bazel服务端生效。

```bash
# bazel shutdown
```
