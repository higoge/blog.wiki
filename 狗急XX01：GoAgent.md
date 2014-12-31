![](https://raw.githubusercontent.com/higoge/image/master/bw01/00.jpg)

#### 0. 狗急跳
最近Gmail被墙了，心里骂娘的话不能说出来，烂在肚子里好了。所谓黑客精神，就是见到被限制自由的东西，都想捣鼓捣鼓。好吧，今天捣鼓下GoAgent。

#### 1. 直接获取
我的网盘链接:http://pan.baidu.com/s/1dDH3uVn 密码:bara。请到GoAgent目录下载goagent-3.0-higoge.zip文档。解压。
运行local/goagent.exe。右下角GoAgent图标点击右键-->设置IE代理-->127.0.0.1:8087。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/01.png)
开启浏览器，就可以使用了。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/02.png)

#### 2. 自己捣鼓
如果你是处女座，不想使用我提供的GoAgent，请看本部分。
请访问址https://github.com/goagent/goagent 。(如果打不开，请多刷新几次，或者将DNS改成8.8.8.8，禁用启用下网卡)
右边点击Download ZIP，下载GoAgent的zip包。建议使用下载工具下载。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/03.png)

解压，修改local/proxy.ini，appid行为higoge01。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/04.png)
网盘下载proxy.user.ini，放置到local目录下。其他同第1。

### 3. 使用自己的账号和appid
我只提供了一个appid，但是每个id每天的流量是1G，虽然用完比较难，但是使用自己的账号比较保险。本部分请先保证能够正常访问google。
A，申请一个google帐户，并登录，跟一般的邮箱申请一样，此处从简。
B，访问https://appengine.google.com/ 。 点击“Create Application”。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/05.png)
输入application的id，如图，点击“check Availability”，检测是否可用。勾选协议，最后点击“Create Application”。默认可以创建25个application，请根据自己的需求多次创建。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/06.png)
成功完成创建如图所示。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/07.png)
C，修改帐号的访问权限，
在登录项下，找到不够安全的应用访问权限，点击。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/08.png)
修改为“启用”。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/09.png)
D，打开GoAgent文件夹下Server/uploader.bat。
输入APPID，为刚才申请的id。多个appid，用|分隔。如：higoge01 | higoge02 | ...。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/10.png)
输入帐号名称和密码。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/11.png)
成功完成上传如图所示。刚才申请的appid，就可以填写到proxy.ini的appid项了。多个appid还是用“|”分隔。
![](https://raw.githubusercontent.com/higoge/image/master/bw01/12.png)
**注**：只上传一次即可，重新安装GoAgent，不需要再次上传。
