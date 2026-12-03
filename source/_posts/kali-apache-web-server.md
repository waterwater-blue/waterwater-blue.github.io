---
title: 把一台 Kali 虚拟机变成 Web 服务器：从打开 SSH 到换掉默认页
date: 2026-12-03 18:20:00
tags:
  - Linux
  - Apache
  - Kali
  - 服务器配置
categories:
  - 课程笔记
---

> 实验环境：VMware Workstation + Kali GNU/Linux Rolling 2026.2
> 服务组件：OpenSSH sshd + Apache/2.4.69
> 访问地址：<http://192.168.75.129>

这次实验的要求不复杂：在一台 Linux 虚拟机上把 Web 服务跑起来，并且能从宿主机访问到。我手上这台机器 IP 是 `192.168.75.129`，开机就带着 Apache，看着像"本来就好的"，但真动手的时候连着踩了两个坑——一次是把系统认错了，一次是服务压根连不进去。

先把环境摆出来。

| 项目 | 值 |
| --- | --- |
| 操作系统 | Kali GNU/Linux Rolling 2026.2 |
| 内核 | 6.19.14+kali-amd64 |
| 主机名 | kali |
| IP 地址 | 192.168.75.129/24（eth0） |
| Web 服务 | Apache/2.4.69 |

## 一、先确认这台机器到底是什么

我一开始的判断是错的。在宿主机浏览器里打开 `192.168.75.129`，页面标题明晃晃地写着 **Apache2 Debian Default Page**，所以第一反应就是"这台装的是 Debian"。

后来把系统信息打出来才发现不对：

```bash
uname -a
cat /etc/os-release
ip a | grep "inet "
hostname
```

![系统信息](/img/kali-apache-web/01-system-info.png)

`PRETTY_NAME="Kali GNU/Linux Rolling"`、`VERSION_ID="2026.2"`，内核是 `6.19.14+kali-amd64`——这是 Kali，不是 Debian。

原因其实很简单：Kali 本身就是基于 Debian 的发行版，Apache 装上去之后沿用的是 Debian 打包的那套默认页，页面上那句 "Debian" 说的是 **Apache 的打包来源**，不是操作系统。这个点挺容易让人看走眼，如果后面要写文档，系统名千万别照着默认页抄。

顺手还发现网卡列表里多出来一张 `docker0 172.17.0.1/16`，说明这台机器上装了 Docker。这次实验用不到，但记一下，后面要做容器相关的实验就不用重新摸环境了。

## 二、把 SSH 打开

我本来打算直接在宿主机上远程操作，结果连不上——22 端口是关的。这时候有两种选择：一直在虚拟机控制台里敲，或者把 SSH 打通之后从宿主机连过去。显然后者舒服得多，所以先解决这个。

先别急着 `apt install`，Kali 默认是带了 openssh-server 的，查一下再说：

```bash
dpkg -l | grep openssh-server
```

确实装着，只是没跑起来。那就启动 + 设成开机自启：

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl status ssh --no-pager
```

![SSH 服务状态](/img/kali-apache-web/02-ssh-service.png)

输出里三件事同时到位：`Created symlink ... /multi-user.target.wants/ssh.service` 说明自启配上了，`Active: active (running)` 说明进程在跑，最后两行 `Server listening on 0.0.0.0 port 22` 和 `on :: port 22` 说明 IPv4 和 IPv6 都在监听。

有个地方当时让我犹豫了一下：上面那行写着 `enabled; preset: disabled`。`preset: disabled` 指的是系统出厂预设把 ssh 设成了禁用，但我手动建了 `multi-user.target.wants` 软链接，所以实际状态是启用的，用 `systemctl is-enabled ssh` 查会返回 `enabled`。这两个词看着矛盾，其实说的不是一回事。

## 三、确认 Apache 的状态

服务能连了，接下来看 Web 服务本身：

```bash
systemctl status apache2 --no-pager
curl -I http://localhost
```

![Apache 状态与响应头](/img/kali-apache-web/03-apache-status.png)

`Active: active (running)`，`Total requests: 1`，进程树里一排 `apache2 -k start` 的 worker——服务是正常的。

`curl -I` 回来的东西更能说明问题：

```text
HTTP/1.1 200 OK
Server: Apache/2.4.69 (Debian)
Content-Length: 10703
```

200 就代表请求被正常处理了。`Server` 那一行也印证了前面说的：Apache 是 Debian 打包的版本，这也解释了默认页为什么长那样。

日志里还有一条 `AH00558: apache2: Could not reliably determine the server's fully qualified domain name`。这是个无害的警告，原因是没配 `ServerName`，Apache 启动时找不到自己的 FQDN 就抱怨一句，不影响任何功能。想让它闭嘴的话，在 `/etc/apache2/apache2.conf` 末尾加一行 `ServerName localhost` 再重启就行。

## 四、从宿主机访问验证

前面都是在虚拟机内部自测，`curl localhost` 通只能证明"本机能访问本机"。真正的验收得从外面看，所以在 Windows 上开浏览器访问：

```text
http://192.168.75.129
```

![宿主机访问默认页](/img/kali-apache-web/04-default-page.png)

那条红色 `It works!` 横幅出来了，说明三个环节都是通的：虚拟机网卡、Apache 监听地址、宿主机到虚拟机的网络。地址栏旁边的"不安全"是因为走的 http，没有证书，正常现象。

## 五、换掉默认页

最后一步，把默认页替换成自己的页面，算是给这台服务器挂个"自己的东西"：

```bash
echo '<h1>Hello, this is my web server</h1><p>192.168.75.129 - Kali Linux</p>' | sudo tee /var/www/html/index.html
sudo systemctl restart apache2
```

然后回浏览器 **Ctrl+F5** 强制刷新（普通 F5 可能读到缓存，看不出变化）：

![自定义页面](/img/kali-apache-web/05-custom-page.png)

页面换过来了。这一步看着简单，但它其实是整个实验里最有意义的一步——前面几步只是在"确认已有服务是好的"，只有把 `/var/www/html/index.html` 换成自己的内容，才算是真的接管了这个站点。

## 踩过的几个坑

**默认页写着 Debian，不代表系统是 Debian。** 这是我这次最大的误判，Kali 基于 Debian，Apache 沿用了 Debian 的默认页。判断系统还是得看 `uname -a` 和 `/etc/os-release`。

**22 端口默认没开。** Kali 装了 openssh-server 但服务不启动，得手动 `systemctl start` 加 `enable` 才能远程连。

**`preset: disabled` 不等于没启用。** 一个是出厂预设，一个是当前实际状态，看 `multi-user.target.wants` 下面有没有软链接最准。

**截图的时候被输出长度坑了一次。** `systemctl status` 的输出特别长，我把它和 `curl -I` 连着敲，结果 curl 那几行被顶到屏幕外面去了，第一张图白截。后来单独跑了一遍 `curl -I` 才截全。要留证据的话，一条命令一张图比较稳。

**文件改了但页面没变？** 先想想缓存，Ctrl+F5 再试。

## 命令速查

```bash
# 系统信息
uname -a && cat /etc/os-release && ip a | grep "inet "

# SSH
dpkg -l | grep openssh-server
sudo systemctl start ssh && sudo systemctl enable ssh
ss -tlnp | grep :22

# Apache
systemctl status apache2 --no-pager
curl -I http://localhost

# 发布页面
echo '<h1>Hello</h1>' | sudo tee /var/www/html/index.html
sudo systemctl restart apache2
```

到这儿，一台只能本机敲命令的 Kali 虚拟机，就变成了一台能从局域网访问、可以随时更新内容的 Web 服务器。
