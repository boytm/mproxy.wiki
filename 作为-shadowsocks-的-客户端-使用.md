# 1. 这里以 shadowsocks-libev 为例

## 1.1. 远端服务器：
### shadowsoks-libev 的 ss-server 监听 TCP、UDP 的 50000 端口
```bash
ss-server -s 0.0.0.0 -p 50000 -k my_password -m aes-256-cfb -a nobody -u
```
备注：
* mproxy 不支持 shadowsocks-libev 提出的 OTA (one time auth 一次性验证)，这个当前也已经被 shadowsocks-libev 给 deprecated 了。
* mproxy 支持 stream cipher、 AEAD cipher （需要 AEAD branch），但有些依赖 libsodium.dll 的 cipher 不支持，见下表：

type | name | shadowsocks(python版) | mproxy(openssl 1.1 版） | mproxy(mbedtls版)
 -|-|-----------------------|-------------------------|-----------------
stream | salsa20 | * |  | 
stream | chacha20 | * |  | 
stream | chacha20-ietf | * |  | *(chacha20)
stream | xchacha20 | * |  | 
stream | aes-{128\|192\|256}-ofb | * | * | *
stream | aes-{128\|192\|256}-ctr | * | * | *
stream | camellia-{128\|192\|256}-cfb | * | * | *
stream | bf-cfb | * | * | 
stream | cast5-cfb | * | * | 
stream | des-cfb | * | * | 
stream | idea-cfb, | * | * | 
stream | rc2-cfb | * | * | 
stream | seed-cfb, | * | * | 
stream | rc4 | * | * | *
stream | rc4-md5 | * | * | *
stream | table | * | * | *
AEAD | chacha20-poly1305 | * |  | 
AEAD | chacha20-ietf-poly1305 | * | *(chacha20-poly1305) | *(chacha20-poly1305) 
AEAD | xchacha20-ietf-poly1305 | * |  | 
AEAD | aes-{128\|192\|256}-gcm | * | * | *
AEAD | aes-{128\|192\|256}-ocb | * | * | 


## 1.2. 本地：
### mproxy 直接作为 shadowsocks 的客户端，并在本地 8081 端口开放 HTTP 代理
```bash
mproxy -s your_server -p 50000 -k my_password -m aes-256-cfb -l 8081 
```

## 1.3. 本地使用方法
本地至此有一个 HTTP 代理: http://127.0.0.1:8081 。
下面分别介绍 浏览器 和 命令行工具 各自的使用
### 浏览器使用方法
设置对所有协议使用相同 HTTP 代理: http://127.0.0.1:8081 即可

### 命令行工具的使用方法
Linux 上使用 git 或者 curl 类工具，一般设置下面环境变量即可
```bash
export HTTP_PROXY=http://127.0.0.1:8081                 
export HTTPS_PROXY=http://127.0.0.1:8081
export ALL_PROXY=http://127.0.0.1:8081 
```

