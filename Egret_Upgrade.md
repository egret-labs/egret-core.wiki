# 升级 Egret 到 1.1 版本

## 步骤 

* 执行 egret upgrade 命令
* 执行成功后，会生成 一份 index.html 和 egret_loader.js 的副本，请按照副本的写法修改对应文件

## 改动日志

* index.html 中去掉了 canvas 节点，现在 canvas节点是在 egret_loader 中生成
* egret_loader 中去掉了 ``` var canvas = document.getElementById("gameCanvas") ```  
 