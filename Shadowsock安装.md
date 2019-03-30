## Server安装

### 环境

* OS: Ubuntu 14.04 LTS
* Cloud: AWS
* User: root

### 安装python-pip及shadowsock

```shell
apt install build-essential python-pip
pip install shadowsocks
```
### 安装setuptools和wheel

```shell
pip install setuptools
pip install wheel

#if Ubuntu 16.04 and above.
pip install --upgrade setuptools
pip install --upgrade wheel
```

### 配置shadowsock

配置文件/etc/shadowsocks.json

```
{
  "server": "0.0.0.0",
  "server_port": 8388,
  "local_address": "127.0.0.1",
  "local_port": 1080,
  "password": "<your_password>",
  "timeout": 300,
  "method": "aes-256-cfb"
}
```

替换下密码

### 关闭防火墙

```shell
ufw disable
```

### 关闭iptables

```shell
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
```

### 启动服务及关闭服务

```shell
ssserver -c /etc/shadowsocks.json -d start
ssserver -c /etc/shadowsocks.json -d stop
```

### 添加开机启动

修改/etc/rc.local,在'exit 0'之前添加启动服务脚本