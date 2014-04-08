# Welcome to the egret wiki!
## 如何配置egret开发环境
### 1.安装nodejs开发环境：
在[Node.js官网](http://nodejs.org/download)下载并安装Node.js 0.10+版本  

在命令行中执行 node 和 npm，确认安装成功
#### Node.js安装失败解决方案FAQ
* 部分MacOS 安装nodejs的pkg安装包时会显示安装失败，可以通过下载nodejs源代码手动编译解决
* 部分Windows安装完成后直接在cmd里输入node和npm，可能会提示找不到该命令。是由于新增的Path路径需要重启才能生效。重启或使用node和npm的绝对路径来运行命令即可。



### 2.安装TypeScript：
命令行运行`npm install -g typescript`安装TypeScript，具体可以参见[TypeScript官网](http://www.typescriptlang.org)

MacOS用戶注意使用sudo命令确保权限

安装成功后，执行 `tsc`命令，确认安装成功


对于ActionScript3.0开发人员来说，可以参考 [这篇文章](http://www.nshen.net/article/2013-05-18/as3-to-typescript) 查看如何从ActionScript3.0迁移到TypeScript

### 3.安装一个JavaScript IDE，推荐SublimeText或WebStorm
#### SublimeText
#### WebStorm
安装WebStorm7开发环境：
[官方下载地址](http://www.jetbrains.com/webstorm/)
> 目前在WebStorm中的FileWatcher存在一个BUG，所以在WebStorm中请勿开启FileWatcher进行自动编译

### 4.安装一个HTTP服务器
MacOS用户可以使用系统自带的服务器，Windows用户推荐采用AppServ
未来Egret将会集成基于Node.js的HTTP服务

### 5.编译Egret项目
参见[这篇文章](https://github.com/egret-team/egret/blob/master/tools/README.md)

### 5.运行Egret Demo
将Egret检出至HTTP服务器的目录层级下
在浏览器中打开 http://localhost/egret/examples/index.html

### 6.调试Egret Web App
在PC端，推荐使用Chrome浏览器进行调试
* 打开Chrome浏览器
* 设置->工具->JavaScript控制台
* 在JavaScript控制台（右下角）设置（齿轮图标）-> 常用 -> 禁用浏览器缓存

当进行好上述设置之后，只要JavaScript控制台处于打开状态，就不会有浏览器缓存，方便调试