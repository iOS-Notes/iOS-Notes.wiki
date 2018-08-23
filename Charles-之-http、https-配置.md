![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-5c8a2583d88afd2b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### Charles安装
官网下载安装[Charles](https://www.charlesproxy.com/download/)

### http 配置

* 查看电脑 IP 地址
在终端上
```
ifconfig en4
```

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-89950831b7209779.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

或者

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-0a774d1072f66794.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 配置手机 `http` 代理

手机必须和电脑连接同一个局域网，点击“设置->无线局域网->选择连接的WiFi”，设置 `http` 代理：

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-180b24c2da236bfd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

端口号：8888，端口号随便写。

### `Charles` 进行 `http` 配置

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-408a9827a4b106ca.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-8804c3edf00e8d24.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

以美团返回的数据为例：

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-23f8f4c75256768d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### https 代理配置

https 代理配置必须要安装 SSL 证书

* 在手机上安装 SSL 证书
点击 Help -> SSL Proxying -> Install Charles Root Certificate on a Mobile Device

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-3f06155569d7e898.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

点击安装，得到 SSL 证书安装的地址

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-afbf08a0e9a92e95.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在手机 Safari 浏览器输入地址 chls.pro/ssl，出现证书安装页面，点击安装

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-aced7f7c60e025de.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-239ad1c85aa702d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* Charles 进行 https 配置

点击 Proxy -> SSL Proxying Settings...

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-8303a9574e6e5276.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

勾选 Enable SSL Proxying，点击 Add。以[https://api.weibo.cn](https://api.weibo.cn/)为例，端口号填写443

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-57107c6cfd7da1c3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-e4cb9ec7e55199fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)