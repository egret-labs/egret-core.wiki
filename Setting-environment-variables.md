设置环境变量
==================

### Mac OS
* 打开一个新的终端，执行以下命令
```
vim ~/.bash_profile
```
* 在其中添加以下内容
```
export EGRET_PATH={your_egret_path}
```

* 关闭并重新打开一个新的终端，执行以下命令
```
echo $EGRET_PATH
```
如果结果与您设置的Egret路径一致，则表明安装正确
