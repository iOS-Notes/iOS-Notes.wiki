一、获取Flutter SDK

要获得 `Flutter`，请先使用 `git` 克隆 `Flutter`，然后将该 `flutter` 工具添加到您的用户路径。运行 `flutter doctor` 显示您可能需要安装的剩余依赖项。

由于国内被墙，需要设置下载镜像：
```
export PUB_HOSTED_URL=https://pub.flutter-io.cn //国内用户需要设置
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn //国内用户需要设置
```

Clone Flutter repo

```
git clone -b beta https://github.com/flutter/flutter.git
```

二、配置环境变量

```
vim ~/.bash_profile
export PATH=`pwd`/flutter/bin:$PATH
source ~/.bash_profile
```

三、运行 flutter doctor

查看是否需要安装其它依赖项来完成安装

```
flutter doctor
```

