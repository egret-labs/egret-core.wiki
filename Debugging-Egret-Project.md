### 如何使用 Chrome调试 Egret应用
* 确认 Chrome是您的默认浏览器
* 执行 ``` egret startserver egret-examples ``` 打开测试项目
> 您也可以直接打开 Chrome浏览器，并手动输入url地址
* 设置->工具->JavaScript控制台，然后您可以看到以下效果
![](images/Debugging-Egret-Project-1.png)

* 为了保证最佳体验，请按住右下角的控制台面板按钮，切换控制台面板的位置为下图所示

![](images/Debugging-Egret-Project-2.png)

### 如何禁用浏览器缓存
* 打开Chrome浏览器
* 设置->工具->JavaScript控制台
* 在JavaScript控制台（右下角）设置（齿轮图标）-> 常用 -> 禁用浏览器缓存
* 当进行好上述设置之后，只要JavaScript控制台处于打开状态，Chrome就不会从缓存中读取任何内容