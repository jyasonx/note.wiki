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

## Client安装

### Windows

[官方教程](https://github.com/shadowsocks/shadowsocks-windows/wiki/Shadowsocks-Windows-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

1. 需要安装.NET Framework 4.6.2 和 Microsoft Visual C++ 2015 Redistributable
2. 下载Shadowsocks客户端
3. 启动shadowsocks.exe后，右键配置服务器IP，端口，密码等
4. 右键选择启动代理（可以在右键菜单中选择代理模式，默认是PAC代理）
