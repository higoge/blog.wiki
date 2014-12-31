![](https://raw.githubusercontent.com/higoge/image/master/bw02/00.jpg)
由于封锁太强烈，GoAgent默认的ip地址不能使用，所以在上一篇中，我提供了proxy.user.ini，里面是一些可用ip地址。本篇介绍使用GoGo-Tester找寻其他可用ip地址。

#### 1. 下载
我的网盘链接:http://pan.baidu.com/s/1dDH3uVn 密码:bara。请到GoAgent目录下载GoGo-Tester。如果运行失败，请更新.NetFrameWork4.0，网盘目录也提供了下载。
或到Google Code下载最新版：https://code.google.com/p/gogo-tester/。

#### 2. 放置
将GoGo Tester.exe放置到GoAgent目录的local目录下，运行。
建议线程数为1，连接超市1000，测试次数10。这样测试出的ip地址相对比较可靠。
![](https://raw.githubusercontent.com/higoge/image/master/bw02/01.png)
点击随机测试，输入要获取的IP数量。点击“确定”，然后去喝茶聊天看电影吧。
![](https://raw.githubusercontent.com/higoge/image/master/bw02/02.png)

#### 3.  导出和应用
在搜索出的IP地址行上点击右键。
可用导出全部IP地址到剪贴板，然后粘贴到proxy.user.ini文档。
![](https://raw.githubusercontent.com/higoge/image/master/bw02/03.png)
也可用应用到GoAgent的用户配置文件。
![](https://raw.githubusercontent.com/higoge/image/master/bw02/04.png)
