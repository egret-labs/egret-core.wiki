# 升级 Egret 到 1.1.0 版本

## 步骤 
* 执行完步骤后，请仔细阅读下“注意事项”和“改动日志”。


* 执行 egret upgrade 命令（如果已经执行过，请继续完成剩余步骤）。

* 请查看html部分是否被修改。左边为原图，右边为修改后的图。
![](upgrade/upgrade_1.1.0_1.png)
> 如果原html里没有```<script src="launcher/egret_require.js"></script>```这段，将会被自动加上。


* 舞台被还原为480*800，请自行改回项目中原来使用的值。

* 检查适配策略是否为原适配策略，如果不是请自行修改。

* 再次编译一下项目
```egret build {your_project} -e```  	

> { your_project } 指的是你的项目名

> 举例，开发者的项目名为 HelloEgret ，那这里要输入 egret build HelloEgret -e ，而不是 egret build { HelloEgret } -e

* 项目验证没问题后请删除副本文件。

## 注意事项

* 执行egret upgrade 命令后，html文件内的gameDiv将会被替换成一个简单的div，原来的html会保存在对应的"copy_name.html"副本中；egret_loader.js将会被替换成最新版本的，原egret_loader.js代码保存在"copy_egret_loader.js"副本中。
> 下图为生成的各个副本文件

![](upgrade/upgrade_1.1.0_3.png)


* 如果项目中使用到了canvas.width、canvas.height，请使用	egret.MainContext.instance.stage.stageWidth和	egret.MainContext.instance.stage.stageHeight代替

* 如果项目中是以DOM方式渲染，请使用最新DOM的第三库。并修改成
```context.rendererContext = new egret.HTML5DOMRenderer();```

* 不再需要```egret.dom.initStage(context.stage);```

* 如果游戏显示底部有部分不显示，请去掉body的overflow的样式。


## 改动日志
* index.html 中去掉了 canvas 节点，现在 canvas节点是在 HTML5CanvasRenderer以及WebGLRenderer中生成。
* egret_loader 中去掉了 
```var canvas = document.getElementById("gameCanvas") ```  以及canvas相关代码。
