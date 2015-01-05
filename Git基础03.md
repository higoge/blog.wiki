#### 10. 分支
```
$ git branch br01 # 创建br01分支
```
```
$ git checkout br01 # 切换到br01分支
切换到分支 'br01'
```
```
$ git checkout -b br02 # 创建并切换到br02分支
切换到一个新分支 'br02'
```
所创建的分支，都是基于当前分支创建的，也可以指定分支创建。

```
$ git checkout -b br03 br01 # 基于br01创建br03，并切换到br03
切换到一个新分支 'br03'
```
![图片来之廖雪峰的官方网站](https://raw.githubusercontent.com/higoge/image/master/git/b02.png)
```
$ git branch # 显示分支 *表示当前所在分支
  br01
  br02
  br03
* master
```
```
$ git merge br01 # 合并分支br01到当前分支
更新 dacd44e..fb3440c
Fast-forward
 01.txt | 1 +
 1 file changed, 1 insertion(+)
```
Fast-forward表示当前合并是快进模式，速度快，但删除分支后，会丢失分支信息。
```
$ git branch -d br01 # 删除分支 可以用-D强制删除
已删除分支 br01（曾为 fb3440c）。
```
建议禁用`Fast forward`模式，git会在merge时产生一个新的commit，从分支历史上就可以看出分支信息。
```
$ git merge --no-ff br03 # 合并br03分支，进制Fast forward模式，此时会产生一个提交，并要求编写msg
Merge made by the 'recursive' strategy.
 01.txt | 1 +
 1 file changed, 1 insertion(+)
```
```
$ git log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%ad) \
%C(bold blue)[%an]%Creset' --abbrev-commit --topo-order --date=short 
*   e353f90 - (HEAD, master) Merge branch 'br03' (2014-12-24) [learnit]
|\
| * fac7935 - (br03) 09 (2014-12-24) [learnit]
|/
* fb3440c - 08 (2014-12-24) [learnit]
* dacd44e - (br02) 04 (2014-12-24) [learnit]
* 9cf50d9 - 03 (2014-12-24) [learnit]
* 2e18697 - 02 (2014-12-24) [learnit]
* 49805b0 - 添加01.txt文档 (2014-12-24) [learnit]
```
![图片来之廖雪峰的官方网站](https://raw.githubusercontent.com/higoge/image/master/git/b03.png)

#### 11. 标签
```
$ git tag v1.0 # 给HEAD创建标签v1.0
```
```
$ git tag v0.9 -m '版本0.9' HEAD~ # 给特定版本创建标签v0.9，并且给标签加信息。
```
```
$ git tag # 显示所有标签
v0.9
v1.0
```
```
$ git tag -d v1.0 # 删除标签v1.0
已删除 tag 'v1.0'（曾为 e353f90）
```

#### 12. 各种show
```
$ git show HEAD # 查看当前版本信息，或某次版本信息
commit e353f90b923056c4a77f87ec286f4643cabfe80b
Merge: fb3440c fac7935
Author: learnit <higoge@gmail.com>
Date:   Wed Dec 24 15:22:05 2014 +0800

    Merge branch 'br03'
```
```
$ git show br02 # 查看br02的HEAD信息
commit dacd44eb03e1f84cac2e34d8f1e1b0fb9c9e0b52
Author: learnit <higoge@gmail.com>
Date:   Wed Dec 24 14:11:59 2014 +0800

    04

diff --git a/01.txt b/01.txt
index 7e556fd..3b6f86c 100644
--- a/01.txt
+++ b/01.txt
@@ -1,3 +1,4 @@
 line01
 02
 03
+04
```
```
$ git show v0.9 # 查看标签v0.9信息
tag v0.9
Tagger: learnit <higoge@gmail.com>
Date:   Wed Dec 24 15:29:36 2014 +0800

版本0.9

commit fb3440ce1930ac61f342a48f1c7f3339148e69ea
Author: learnit <higoge@gmail.com>
Date:   Wed Dec 24 15:10:14 2014 +0800

    08

diff --git a/01.txt b/01.txt
index 3b6f86c..f12be70 100644
--- a/01.txt
+++ b/01.txt
@@ -2,3 +2,4 @@ line01
 02
 03
 04
+08
```
