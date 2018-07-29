一、获取Flutter SDK

要获得Flutter，请先使用git克隆Flutter，然后将该flutter工具添加到您的用户路径。运行 flutter doctor 显示您可能需要安装的剩余依赖项。

由于国内被墙，需要设置下载镜像；
export PUB_HOSTED_URL=https://pub.flutter-io.cn //国内用户需要设置
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn //国内用户需要设置

Clone Flutter repo

git clone -b beta https://github.com/flutter/flutter.git

由于一些flutter命令需要联网获取数据，如果您是在国内访问，由于众所周知的原因，直接访问很可能不会成功。


export PATH=`pwd`/flutter/bin:$PATH