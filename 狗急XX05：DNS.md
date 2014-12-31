![](https://raw.githubusercontent.com/higoge/image/master/bw05/00.jpg)
有些网站，并不是完全被墙，只是DNS污染。ISP受XX控制，使得日常使用DNS服务器，将域名对应的IP更改为不可用IP，导致网站无法访问。

解决办法一种是修改hosts文件，添加域名与IP地址的对应。但是每个网站都去添加，显然太麻烦。另一种方式就是修改DNS。

#### 1. 直接修改网卡的DNS
Google Public DNS：8.8.8.8
OPEN DNS：208.67.222.222 208.67.220.220
阿里DNS： 223.5.5.5 223.6.6.6

#### 2. 使用DNSCrypt软件
我的网盘链接:http://pan.baidu.com/s/1dDH3uVn 密码:bara。到DNSCrypt目录下载。
下载DNSCryptWin-v0.0.6.exe，并安装。
也可到https://github.com/opendns/dnscrypt-win-client下载。
运行OpenDNSCript，右下角小灯变绿即可。
![](https://raw.githubusercontent.com/higoge/image/master/bw05/01.png)
有些网站就可以访问了。
![](https://raw.githubusercontent.com/higoge/image/master/bw05/02.png)
注意，如果使用了小米随身WiFi，可能会引起OpenDNS不好用。
