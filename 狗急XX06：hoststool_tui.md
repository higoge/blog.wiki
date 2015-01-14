![](https://raw.githubusercontent.com/higoge/image/master/bw06/00.jpg)  

前面的文章也提到过，对于DNS污染的屏蔽方法，可以通过修改hosts文件进行翻墙。即，强制绑定域名和IP地址的映射。但每个网站都进行修改编写，确实也很麻烦。偶尔发现可以批量修改hosts的软件，hoststool，介绍下其使用方法。

#### 1. 获取
我的网盘链接:http://pan.baidu.com/s/1dDH3uVn 密码:bara。到hoststool_tui文件夹下下载rar包，并解压。

#### 2. 运行
运行hoststool.exe。
![](https://raw.githubusercontent.com/higoge/image/master/bw06/01.png)
请注意上图中的数字编号。

点击编号1，选择服务器。四个选项中总有一个会连接成功。
![](https://raw.githubusercontent.com/higoge/image/master/bw06/02.png)

点击按钮5下载最新的数据文件。
![](https://raw.githubusercontent.com/higoge/image/master/bw06/03.png)

点击按钮2备份系统原hosts文件。
![](https://raw.githubusercontent.com/higoge/image/master/bw06/04.png)

点击按钮6，更改hosts。  
![](https://raw.githubusercontent.com/higoge/image/master/bw06/05.png)  

点击“yes”。  
![](https://raw.githubusercontent.com/higoge/image/master/bw06/06.png)

点击按钮7退出。

#### 3. 验证
浏览器打开Dropbox测试一下。  
![](https://raw.githubusercontent.com/higoge/image/master/bw06/07.png)

**注意**：因为我们的访问是通过直接修改的hosts，并非从DNS获取的IP地址，所以有些浏览器会报出可疑重定向的警告，忽略即可。

#### 4. 查看hosts文件
文本编辑器打开c:\Windows\System32\drivers\etc\hosts文件，里面有8000多行host。
![](https://raw.githubusercontent.com/higoge/image/master/bw06/08.png)

#### 5. 还原
点击按钮3，选择备份的hosts文件进行还原即可。
