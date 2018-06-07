### 简介
[Alcatraz](https://github.com/alcatraz/Alcatraz)是一个能帮你管理 `Xcode` 插件、模版及颜色配置的工具。

### 安装和删除
#### 方法一

在命令行中输入如下指令：
```
curl -fsSL https://raw.github.com/supermarin/Alcatraz/master/Scripts/install.sh | sh
```

![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/Alcatraz/alcatraz_4.png)

注意：<br>
在安装的过程中需要先把 `Xcode` 退出，等安装完成之后重新打开 `Xcode`，打开之后，弹出如下图所示，选择 `load bunble`。

![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/Alcatraz/alcatraz_5.png)

此时打开的Xcode中可以检查是否安装成功。
![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/Alcatraz/alcatraz_6.png)

#### 方法二

下载[Alcatraz](https://github.com/alcatraz/Alcatraz)，`command + r` 运行，完成后 `command + q` 退出 `Xcode` 重启。

可以使用如下命令来删除:
```
rm -rf ~/Library/Application\ Support/Developer/Shared/Xcode/Plug-ins/Alcatraz.xcplugin
rm -rf ~/Library/Application\ Support/Alcatraz/
```

### 二、解决 `Xcode 8` 以后的 `Alcatraz` 等插件不可用问题。

```
sudo gem install update_xcode_plugins
update_xcode_plugins
update_xcode_plugins --unsign
```

重启的 `Xcode`，会弹出对话框，选择"Load Bundles"： 
![图示](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/image7.png)