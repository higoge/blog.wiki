![00](https://raw.githubusercontent.com/higoge/image/master/git/01.jpg)
#### 添加远程仓库关联
```
git remote add [远程仓库名] [远程仓库url]
```
举个栗子：
```
$ git remote add origin git@github0123:jeremy0123/fetch.git
```
origin是远程仓库的别名，通常默认的远程仓库都叫origin。
当然也可以添加其他的远程仓库进行关联，并且仓库名称可以不一样。
```
$ git remote add abc git@github.com:higoge/def.git
```
将远程def.git仓库与本地仓库关联，并且取名为abc。
origin是默认的名称，除了`git fetch`下会默认获取外(第04节介绍)，这个默认名暂时没有别的用途，可以随时修改。

#### 远程仓库修改
```
git remote rename [旧仓库名] [新仓库名]
```
举个栗子：
```
$ git remote rename origin origin02
```
将远程仓库origin改名为origin02。

#### 删除远程仓库
```
git remote remove [远程仓库名]
```

#### 显示远程仓库的信息 
```
$ git remote -v
abc     git@github.com:higoge/def.git (fetch)
abc     git@github.com:higoge/def.git (push)
origin  git@github0123:jeremy0123/fetch.git (fetch)
origin  git@github0123:jeremy0123/fetch.git (push)
```
