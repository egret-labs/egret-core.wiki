高性能JS-C Binding 原生支持架构
---------------------
Egret选择在1.0 beta版本推出之时也一并发布了Egret原生打包对于Android系统的支持方案（具体的架构可以参考下图），我们主要可以为开发者提供一个使用TypeScript语言进行游戏逻辑的高级编写后，只用这一套代码就能通过2种方式分别对Web浏览器和原生提供支持。


架构设计
---------------------

原生支持主要是我们在打包方案里封装了一个对于JavaScript逻辑进行解释的SpiderMonkey模块，同时还将渲染，事件，声音原本浏览器完成的环节做了一个对于系统层的映射驱动封装，项目中具体体现为一个封装好的库供打包时调用，通过这个驱动层，就实现了从浏览器Canvas绘制到系统底层硬件加速绘制的一个映射关系。开发者只需要按照我们的Egret Android打包支持规范即可将自己的游戏脚本与我们封装好的Lib库进行原生编译和打包，从而生成原生应用类型。

![](images/A-Introduction-To_Egret_native-Solution-1.jpg)


部署步骤
--------------------
#### 步骤一：安装 apktool
* 下载apktool
* 将其添加至环境变量的PATH变量
* 在命令行执行 ``` apktool ```，确认安装成功

#### 步骤二：安装 Android SDK（可选）
此步骤非必须，安装 Android SDK 主要是为了实现输出调试日志以及自动安装 apk文件到手机上
* 下载 Android SDK
* 将 {Android SDK}/platform-tools/添加至环境变量的PATH变量（可选）
* 在命令行执行 ``` adb ```，确认安装成功

#### 步骤三：下载 Egret Android Packager 

#### 步骤四：生成一个 Android应用签名
* 安装 java jdk
* 执行 ```keytool -genkey```生成一个签名

### 步骤四：创建新项目
``` egret create HelloEgret --runtime native```

#### 步骤五：部署打包
执行以下脚本
``` egret publish_to_native HelloEgret ```

如果您已经安装了 Android SDK，并确认您的Android设备与PC相连并打开了USB调试，您的应用会被自动安装进手机中，否则将会在当前目录下生成 apk 文件




开发规范与注意事项
---------------------
