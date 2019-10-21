在不考虑 APP 在后台被 kill 的情况：<br/>

进入后台:

方法 | 作用
:-------------:|:-------------:
`applicationWillResignActive` | 点击 Home 键，app 开始准备进入后台，<br/>这个时候会进入该回调，意味着 app 被挂起，进程即将失去活跃。<br/>经过不严谨的测试，大约有 10 分钟左右的时间用来处理事务。
`applicationDidEnterBackground` | 当 applicationWillResignActive 回调方法完全执行完毕后，<br/>会进入 applicationDidEnterBackground 。


进入前台:

方法 | 作用
:-------------:|:-------------:
`applicationWillEnterForeground` |  在 app 未被杀死的情况下，点击 icon 再次进入 app，<br/> 重新回到前台之前会先进入 `applicationWillEnterForeground` 回调
`applicationDidBecomeActive` | 当 `applicationWillEnterForeground` 执行完毕后，<br/>会进入 applicationDidBecomeActive 回调，正式回归活跃。


前后台切换，主要的坑点在于：VC中并没函数会调用，尤其注意：VC 相关的 Appear 和 Disappear 函数并不会被调用。想在VC中监听切换，只能监听通知，每个在appdelegate的生命代理方法都有对应的通知。

如果考虑 APP 在后台被 kill 的情况：

进入后台后，如果没有后台运行权限及功能，可能在一段时间后被系统 kill 掉，再次进入app后，会重新进入启动流程。


方法 | 作用
:-------------:|:-------------:
main() 函数: | 这个阶段一般是 可执行 .o 文件，动态库加载，objc 类注册，category 类注册，<br/>selector 唯一性检查，+(void)load 方法，C++ 静态全局变量的创建等。<br/>
`didFinishLaunchingWithOptions` | 用户点击 icon 启动 app，或者被 kill 后以任何方式进入 app，<br/> 在 main() 执行后，会进入 didFinishLaunchingWithOptions 回调，<br/>处理首屏渲染，以及其他业务相关的事件，例如监听事件，<br/>配置文件读写或者 SDK 初始化等等。
`applicationDidBecomeActive` | 在 didFinishLaunchingWithOptions 方法作用域结束后，<br/>会进入 applicationDidBecomeActive 回调，<br/>也正式意味着 app 已经处于活跃状态。
rootViewController 的相关的 Appear 函数 | 注意：此时 rootViewController 的相关的 Appear 函数会被调用。
