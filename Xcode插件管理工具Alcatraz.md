Alcatraz 是一款 Xcode 中的插件管理工具，可以用来管理的 Xcode 的插件，模版以及颜色配置的工具。

### 一、如何安装
#### 方法一

在命令行中输入如下指令：
```
curl -fsSL https://raw.github.com/alcatraz/Alcatraz/master/Scripts/install.sh | SH
```

![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/image4.png)

注意：在安装的过程中需要先把Xcode退出，等安装完成之后重新打开Xcode。打开之后，弹出如下图所示，选择load bunble。
![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/image5.png)

此时打开的Xcode中可以检查是否安装成功。

#### 方法二

下载(Alcatraz)[https://github.com/alcatraz/Alcatraz]并命令+ r运行，完成后命令+ q退出XCode重启。注意需要检查XCode偏好设置如下：
![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/image6.png)

### 二、解决Xcode 8以后的Alcatraz等插件不可用问题

sudo gem install update_xcode_plugins


update_xcode_plugins

update_xcode_plugins --unsign

重启的Xcode中

重启Xcode之后会弹出对话框，选择“Load Bundles”： 
![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/image7.png)