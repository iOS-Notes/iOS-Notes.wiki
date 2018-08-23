### 如何快速的查看一段代码的执行时间。

```
#define TICK   NSDate *startTime = [NSDate date];
#define TOCK   NSLog(@"Time: %f", -[startTime timeIntervalSinceNow]);
```

在想要查看执行时间的代码的地方进行这么处理

```
TICK
//do your work here
TOCK
```

### view 的锯齿化的问题

在使用view的缩放的时候，layer.border.width随着view的放大，会出现锯齿化的问题，解决这个问题需要设置这个属性。
```
self.layer.allowsEdgeAntialiasing = YES;
```

### 九宫格常用的宏

[九宫格demo地址](https://github.com/iOS-Advanced/iOS-Advanced/tree/master/sourcecode/SudokuDemo)

```
/**************************无间距****************************/
/** 设置格子的X坐标
 * SUPERVIEW 指九宫格每个小格子的父视图
 * WIDTH     指九宫格每个小格子的宽度  int width = (VVS_SCREEN_WIDTH - (colunm - 1) * margin) / colunm;
 * COLUMN    指九宫格的纵向列数
 * 注意： MARGIN 和 WIDTH不能都是CGFloat
 */
#define CELL_X_WITH_SUPERVIEW_AND_WIDTH(SUPERVIEW,WIDTH,COLUMN) SUPERVIEW.subviews.count % COLUMN * WIDTH

/** 设置格子的Y坐标
 * SUPERVIEW 指九宫格每个小格子的父视图
 * WIDTH     指九宫格每个小格子的宽度  int width = (VVS_SCREEN_WIDTH - (colunm - 1) * margin) / colunm;
 * COLUMN    指九宫格的纵向列数
 * 注意： MARGIN 和 WIDTH不能都是CGFloat
 */
#define CELL_Y_WITH_SUPERVIEW_AND_HEIGHT(SUPERVIEW,HEIGHT,COLUMN) SUPERVIEW.subviews.count / COLUMN * HEIGHT

/**************************有间距****************************/
/** 设置格子的X坐标
 * SUPERVIEW 指九宫格每个小格子的父视图
 * WIDTH     指九宫格每个小格子的宽度  int width = (VVS_SCREEN_WIDTH - (colunm - 1) * margin) / colunm;
 * COLUMN    指九宫格的纵向列数
 * MARGIN    指格子之间的横向间距
 * 注意： MARGIN 和 WIDTH不能都是CGFloat
 */
#define CELL_X_WITH_PARAMETERS(SUPERVIEW,WIDTH,COLUMN,MARGIN) SUPERVIEW.subviews.count % COLUMN * WIDTH + SUPERVIEW.subviews.count % COLUMN  * MARGIN

/** 设置格子的Y坐标
 * SUPERVIEW 指九宫格每个小格子的父视图
 * HEIGHT    指九宫格每个小格子的高度
 * COLUMN    指九宫格的纵向列数
 * MARGIN    指格子之间的纵向间距
 * 注意： MARGIN 和 HEIGHT不能都是CGFloat
 */
#define CELL_Y_WITH_PARAMETERS(SUPERVIEW,HEIGHT,COLUMN,MARGIN) SUPERVIEW.subviews.count / COLUMN * HEIGHT + SUPERVIEW.subviews.count / COLUMN * MARGIN

/**************************有间距、有边距****************************/
/** 设置格子的X坐标
 * SUPERVIEW 指九宫格每个小格子的父视图
 * WIDTH     指九宫格每个小格子的宽度 int width = (VVS_SCREEN_WIDTH - (colunm + 1) * margin) / colunm;
 * COLUMN    指九宫格的纵向列数
 * MARGIN    指格子之间的横向间距 和 外边距
 * 注意： MARGIN 和 WIDTH不能都是CGFloat
 */
#define CELL_X_WITH_EDGE_PARAMETERS(SUPERVIEW,WIDTH,COLUMN,MARGIN) SUPERVIEW.subviews.count % COLUMN * WIDTH + (SUPERVIEW.subviews.count % COLUMN + 1) * MARGIN

/** 设置格子的Y坐标
 * SUPERVIEW 指九宫格每个小格子的父视图
 * HEIGHT    指九宫格每个小格子的高度
 * COLUMN    指九宫格的纵向列数
 * MARGIN    指格子之间的纵向间距 和 外边距
 * 注意： MARGIN 和 HEIGHT不能都是CGFloat
 */
#define CELL_Y_WITH_EDGE_PARAMETERS(SUPERVIEW,HEIGHT,COLUMN,MARGIN) SUPERVIEW.subviews.count / COLUMN * HEIGHT + (SUPERVIEW.subviews.count / COLUMN + 1) * MARGIN
```

### NSUserDefaults

`NSUserDefaults` 适用于快速读取小规模的数据

```
NSUserDefaults *standardDefaults = [NSUserDefaults standardUserDefaults];
```

写入数据
```
NSString *string = @"hahaha";
[standardDefaults setObject:string forKey:@"myKey"];
[standardDefaults synchronize];// 写完别忘了同步
```

读取数据
```
NSString *value = [standardDefaults objectForKey:@"myKey"];
```
`NSUserDefaults` 可以理解成键值对

有时在写数据之前，想判断下这个健是否已经设置过默认值
```
NSUserDefaults *standardDefaults = [NSUserDefaults standardUserDefaults];
if ([standardDefaults stringForKey:@"favoriteColor"] == nil) {
    [standardDefaults setObject:@"Green" forKey:@"favoriteColor"];
    [standardDefaults synchronize];
}
```
其实可以使用 `registerDefaults:`

```
NSUserDefaults *standardDefaults = [NSUserDefaults standardUserDefaults];
[standardDefaults registerDefaults:@{@"favoriteColor": @"Green"}];
[standardDefaults synchronize];
```

每次程序启动的时候调用 `registerDefaults:` 方法都是安全的，完全可以将这个方法的调用放到 `applicationDidFinishLaunching:` 方法中，这个方法永远都不会覆盖用户设置的值。

但是并不是所有类型的对象都能够直接放入 `NSUserDefaults`，`NSUserDefaults` 只支持 `Foundation` 类型的对象，如果自定义 `NSObject` 对象存入 `NSUserDefaults` 就要实现 `NSCoding` 协议了，比如：

```
@interface Person : NSObject<NSCoding>

@property (nonatomic, copy) NSString *age;
@property (nonatomic, copy) NSString *name;

- (id)initWithCoder:(NSCoder *)coder;
- (void)encodeWithCoder:(NSCoder *)coder;

@implementation Person
- (id)initWithCoder:(NSCoder *)coder {
    if (self = [super init]) {
        self.age  = [coder decodeObjectForKey:@"age"];
        self.name = [coder decodeObjectForKey:@"name"];
    }
    return self;
}

- (void)encodeWithCoder: (NSCoder *)coder {
    [coder encodeObject:self.age forKey:@"age"];
    [coder encodeObject:self.name forKey:@"name"];
}
```

然后再存取时通过 `NSData` 做载体：

存入

```
NSUserDefaults *standardDefaults = [NSUserDefaults standardUserDefaults];
Person *person = [[Person alloc] init];
NSData *personData = [NSKeyedArchiver archivedDataWithRootObject:person];
[standardDefaults setObject:personData forKey:@"personKey"];
[standardDefaults synchronize];
```

读取
```
NSData *newPersonData = [standardDefaults objectForKey:"personKey"];
Person *Person = [NSKeyedUnarchiver unarchiveObjectWithData:newPersonData];
```






#### AFNetworking网络请求返回3840错误解决方案
####场景：
在日常开发的时候，跟PHP对接接口的时候，可能会有这样的约定，接口正常返回的数据信息或者一些用于提示用户和开发者的错误信息，使用AFNetworking解析成功的时候会以`code、mag、data`这种返回：
```
{
  code = 0;
  data = <__NSArrayI 0x600000646270>(
        10号线,
        天通苑,
        回龙观,
        青年路
  )
  mag = @""; 
}   
```
针对这种情况，只需要判断`code`码即可，根据不同的`code`码显示不同的信息。
但是，有可能跟PHP对接接口的时候，遇到这总情况，接口正常返回的数据信息如下：
![image.png](http://upload-images.jianshu.io/upload_images/588630-3c4fba89a97b5027.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

一些用于提示用户和开发者的错误信息会已，都会在`error`里面显示，比如：
![image.png](http://upload-images.jianshu.io/upload_images/588630-10c0b721ed855e6c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

针对这总情况的时候，怎么去解析`error`里面的信息，下面是解决方案：
![image.png](http://upload-images.jianshu.io/upload_images/588630-051243a5a59dc7c2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](http://upload-images.jianshu.io/upload_images/588630-f0d08a1faece9c1a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

只需要在`failure`里面添加下面的代码。
```
NSData *data = error.userInfo[AFNetworkingOperationFailingURLResponseDataErrorKey];  
  if (data != nil) {  
      NSString *error = [[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding];  
      NSLog(@"error--%@", error); // 就可以获取到错误时返回的body信息。  
}   
```
从AFNetworking源码中可以看出，`AFNetworkingOperationFailingURLResponseDataErrorKey`这个`key`对应着`error`里面的`useInfo`的data。
![image.png](http://upload-images.jianshu.io/upload_images/588630-d58b93eb5b1cf9f9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 修改Xcode自身生成的文件注释

![image.png](http://upload-images.jianshu.io/upload_images/588630-4bf2cb3303d0737c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

首先右键：
`Xcode -->选项-->在Finder中打开-->右键-->显示包内容-->Contents-->Developer-->Platforms-->iPhoneOS.platform-->Developer-->Library-->Xcode-->Templates-->File Templates-->Source-->Cocoa Touch Class.xctemplate`

![image.png](http://upload-images.jianshu.io/upload_images/588630-d3d92060e35f5035.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](http://upload-images.jianshu.io/upload_images/588630-a03804a62c7a32b3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注释就是我们要修改的，注意格式，跟我们创建文件的头部注释是一样的。

这里用到了几个系统的预处理宏定义，包括`__FILENAME__`、`__PROJECTNAME__`、`__FULLUSERNAME__`、`__DATE__`和`__COPYRIGHT__`，分别表示的是文件名、项目名称、系统用户全称、当前日期和版权声明，这些宏定义可以用在我们修改之后的注释中，然后，自定义注释的格式，退出Xcode重新运行，然后创建新类，我们就会发现新的类文件格式：

![image.png](http://upload-images.jianshu.io/upload_images/588630-72cca3036d0c01dc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 忽略不必要的警告⚠️
```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Warc-performSelector-leaks"
        return [target performSelector:action withObject:params];
#pragma clang diagnostic pop
```

#### iterm2 安装 powerline
![image.png](http://upload-images.jianshu.io/upload_images/588630-e73b9898b463af93.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 解决方案
```
pip install powerline-status --user
```

#### 获取float的前两位小数
当我们直接把 float 转为 NSString 会发现小数点后有很多小数，可以按照需求截取几位小数：
```
NSString *strDistance = [NSString stringWithFormat:@"%.xf", kilometers]; // x表示具体显示多少位
```

#### pop 到指定 ViewController
`UINavigationController` 有个 `Property`，是一个存储所有 `push` 进 `navigationcontroller` 的视图的集合，是一个栈结构，当我们要 `pop` 到某个 `ViewController` 的时候，直接用 `for in` 去遍历 `viewControllers` 即可:
```
for (UIViewController viewController in self.navigationController.viewControllers) {
    if ([viewController isKindOfClass:[AccountManageViewController class]]) {
        [self.navigationController popToViewController:viewController animated:YES];
    }
}
```

#### 通过 View 获取 ViewController
为了做到数据与视图的分离，我们一般会将一个页面的局部视图以自定义 `UIView` 的方式独立出来，如果在该视图中有触发事件(事件处理不需要父视图的上下文)，就会遇到在 `UIView` 中获取 `UIViewController` 的情况，可以写一个 `UIView` 的范畴 `UIView(UIViewController)`：
```
#pragma mark - 获取当前view的viewcontroller
+ (UIViewController *)getCurrentViewController:(UIView *) currentView {
       for (UIView* next = [currentView superview]; next; next = next.superview) {
             UIResponder *nextResponder = [next nextResponder];
             if ([nextResponder isKindOfClass:[UIViewController class]]) {
                  return (UIViewController *)nextResponder;
             }
      }
     return nil;
}
```

#### 为文本加上下划线
基本就是用 `NSMutableAttributedString` 代替原来的 `NSString`，然后为文本长度的 `range` 内添加一个下划线的属性。
```
NSMutableAttributedString *string = [[NSMutableAttributedString alloc] initWithString:button.titleLabel.text];
NSRange strRange = {0,[string length]};
[string addAttribute:NSUnderlineStyleAttributeName value:[NSNumber numberWithInteger:NSUnderlineStyleSingle] range:strRange];
[button setAttributedTitle:string forState:UIControlStateNormal];
```

#### 二级页面隐藏 tabbar

一般会在 `TabBarController` 中设置多个 `NavigationController` 作为各个 `tab` 的 `ViewController`。我们只要写一个 `BaseViewController`，在其中重写 `pushViewController:animated` 方法，在其中判断是否需要隐藏就行。设置 `hidesBottomBarWhenPushed` 属性来控制在跳转的时候隐藏。

```
- (void)pushViewController:(UIViewController *)viewController animated:(BOOL)animated {
    if (self.viewControllers.count) {
        viewController.hidesBottomBarWhenPushed = YES;
    }
    [super pushViewController:viewController animated:animated];
}
```

#### 设置Xcode在release下执行静态分析
在`Build Settings`选项中的搜索栏中搜索关键字`analyze during ‘Build’`，将`Release`下面设置为`Yes`即可。

#### iOS cocoapods一些用法备忘

一般我们在Podfile文件中指定在某个特定的scheme下引用某个框架,写法如下：
```
pod 'PgyUpdate', :configurations => ['Adhoc','AdhocDebug']
pod 'Reveal-iOS-SDK', '1.5.1', :configurations => ['Debug']
```

可以指定某个自定义框架的地址：
```
pod 'zucheLib_Category', :git => 'http://10.3.4.127:8888/ios_team/zuchelib_category.git', :tag => ‘0.1.2’
```

如果在自定义的框架下，我们使用#if DEBUG这种定义模式来区分，那么在默认Pods中是无效的。需要使用以下方法打开Debug的编译配置：

```
post_install do |installer_representation|
    installer_representation.pods_project.targets.each do |target|
        if target.name == 'zucheLib_Networking'
            target.build_configurations.each do |config|
                if config.name != 'Release'
                    config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= ['$(inherited)', 'DEBUG=1']
                end
            end
        end
    end
end
 ```

如果多个target都需要引用某些公共的Pods类库框架可以使用如下写法：
 ```
def shared_pods
    platform :ios, '7.0'
    inhibit_all_warnings!  # 关闭所有警告
    #network
    pod 'AFNetworking', '~> 3.0'
end
target "XXXXXXX" do
    shared_pods
end
 ```

#### UILabel设置行间距并且计算文本高度所占内容

有时候我们在有些文本设计中需要对行间距有一些特殊的要求，那么uilabel是不能直接设置行间距的，那么我们应该如何来设置行间距呢?

设置行间距
```
NSMutableAttributedString *attributedString = [[NSMutableAttributedString alloc] initWithString:self.stringData];
NSMutableParagraphStyle *paragraphStyle = [[NSMutableParagraphStyle alloc] init];
[paragraphStyle setLineSpacing:10]; // 调整行间距
[attributedString addAttribute:NSParagraphStyleAttributeName value:paragraphStyle range:NSMakeRange(0, [self.stringData length])];
contentLabel.attributedText = attributedString;
 ```
计算带有行间距的文本的高度
 ```
- (CGSize)getSizeWithLabelString:(NSString *)text
                             font:(UIFont *)font
                             width:(NSInteger)width
                             lineSpace:(NSInteger)lineSpace {
    NSMutableAttributedString *attributedString =
    [[NSMutableAttributedString alloc] initWithString:text];
    NSMutableParagraphStyle *paragraphStyle =
    [[NSMutableParagraphStyle alloc] init];
    
    [paragraphStyle setLineSpacing:lineSpace];
    [attributedString addAttribute:NSParagraphStyleAttributeName
                             value:paragraphStyle
                             range:NSMakeRange(0, text.length)];
    
    CGSize stringSize =
    [text boundingRectWithSize:CGSizeMake(width, MAXFLOAT)
                       options:NSStringDrawingUsesLineFragmentOrigin |
     NSStringDrawingUsesFontLeading |
     NSStringDrawingTruncatesLastVisibleLine
                    attributes:@{
                                 NSFontAttributeName : font,
                                 NSParagraphStyleAttributeName : paragraphStyle
                                 } context:nil].size;
    
    return stringSize;
}
```

#### iOS动态获取UILabel的高度和宽度
在使用UILabel存放字符串时，经常需要获取label的长宽数据，本文列出了部分常用的计算方法。

1.获取宽度，获取字符串不折行单行显示时所需要的长度：

```
CGSize titleSize = [aString sizeWithFont:font constrainedToSize:CGSizeMake(MAXFLOAT, 30)];
```
注：如果想得到宽度的话，size的width应该设为MAXFLOAT。

2.获取高度，获取字符串在指定的size内(宽度超过label的宽度则换行)所需的实际高度：
```
CGSize titleSize = [aString sizeWithFont:font constrainedToSize:CGSizeMake(label.frame.size.width, MAXFLOAT) lineBreakMode:UILineBreakModeWordWrap];
```

注：如果想得到高度的话，size的height应该设为MAXFLOAT。

3.实际编程时，有时需要计算一段文字最后一个字符的位置，并在其后添加图片或其他控件（如info图标），下面代码为计算label中最后一个字符后面一位的位置的方法。
```
CGSize sz = [label.text sizeWithFont:label.font constrainedToSize:CGSizeMake(MAXFLOAT, 40)];
CGSize linesSz = [label.text sizeWithFont:label.font constrainedToSize:CGSizeMake(label.frame.size.width, MAXFLOAT) lineBreakMode:UILineBreakModeWordWrap];
if (sz.width <= linesSz.width) { //判断是否折行
    lastPoint = CGPointMake(label.frame.origin.x + sz.width, label.frame.origin.y);  
} else {  
    lastPoint = CGPointMake(label.frame.origin.x + (int)sz.width % (int)linesSz.width,linesSz.height - sz.height);  
}
```

ios7以后废弃了以上方法，转而采用下面这种方式来计算：
```
NSMutableParagraphStyle *pstyle = [[NSMutableParagraphStyle alloc] init];
pstyle.lineBreakMode = NSLineBreakByWordWrapping;
CGSize titleSize = [titleString sizeWithAttributes:@{NSFontAttributeName: [UIFont systemFontOfSize:self.data.titleFontSize],NSParagraphStyleAttributeName:pstyle}];
CGRect titleRect = [titleString boundingRectWithSize:titleSize
                                                options:NSStringDrawingUsesLineFragmentOrigin
                                             attributes:@{NSParagraphStyleAttributeName: pstyle} context:nil];
```

#### 执行brew install node
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-793ef15de365f1bb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
```
Error：Cannot write to /usr/local/Cellar
```
解决方法：
Check the permissions:
```
ls -ld /usr/local/Cellar
```
Open them up for writing:
```
sudo chmod a+w /usr/local/Cellar
```

#### Xcode插件管理器Alcatraz的安装和使用
一、简单说明
`Alcatraz` 是一款 `Xcode` 的插件管理工具，可以用来管理 `XCode` 的插件、模版以及颜色配置的工具。
二、如何安装
1、github地址:https://github.com/alcatraz/Alcatraz
2、安装方法
方法一：在命令行中输入如下指令：
```     
curl -fsSL https://raw.github.com/alcatraz/Alcatraz/master/Scripts/install.sh | sh
```
图示:
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-609de1747b4c033c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注意：
在安装的过程中需要先把 `XCode` 退出，等安装完成之后重新打开 `XCode`。等 `Alcatraz successfully installed`，表示已经安装成功了。打开之后，会弹窗如下图所示，选择 `load bunble`。

方法二：通过上面的 `github` 地址下载 `Alcatraz` 并 `command +r` 运行，完成后 `command+q` 退出 `XCode` 重启。

此时打开 `XCode` 可以检查是否安装成功。

![屏幕快照 2016-07-18 下午10.39.51.png](http://upload-images.jianshu.io/upload_images/588630-0dc8ecbff623ad0a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

三、如何使用
1、如何使用 `Alcatraz` 来安装插件
`Alcatraz` 安装成功后，选择` Window->package Manager`，会打开 `Alcatraz` 的工作窗口。假设我们需要安装的[VVDocumenter-Xcode](https://github.com/onevcat/VVDocumenter-Xcode)插件，那么在搜索框中直接搜索[VVDocumenter-Xcode](https://github.com/onevcat/VVDocumenter-Xcode)即可。搜索完成之后界面显示如下。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-6fad2160e88deb6e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
点击 `INSTALL` 即可安装该插件，插件安装完成之后。显示如下，`INSTALL` 按钮变成 `REMOVE` 按钮。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-471e493415f3e7e7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`command+q` 把 `XCode` 退出，重新打开，选择下图中的 `load bundle` 按钮，到此 [VVDocumenter-Xcode](https://github.com/onevcat/VVDocumenter-Xcode) 就已经安装好了，可以直接使用。

![450136-20151114165155087-84937224.png](http://upload-images.jianshu.io/upload_images/588630-e54e05e21841860a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、如何使用 `Alcatraz` 来卸载插件
我们可以通过 `Alcatraz` 来查看当前 `XCode` 中集成了哪些插件。如果要卸载相关插件非常简单，点击插件左边的 `Remove` 按钮即可。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-d1ccceafdb72d5dc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

四、如何卸载
命令行输入：
```
rm -rf ~/Library/Application\ Support/Developer/Shared/Xcode/Plug-ins/Alcatraz.xcplugin
```

#### 神器iTools的巧妙使用

这几天，公司项目不怎么忙，然后利用些业余的时间，想仿一个app。下面介绍一下如果获取其他app的图片资源：
步骤
1、在MacX下载iTools软件，并安装，直接在百度上搜也能找到。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-9d8944eded38ceaf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
2、双击安装iTools，安装陈宫之后，在iTools中点击资源库，如果你连接上你的iPhone，这个按钮就在右上角，若没有连接iPhone,该按钮就在坐下角。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-245e9c5096661c18.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-265d9ffa8e090bcd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
3、左边有网络资源和手机资源，点击网络资源下的苹果应用，在右上角搜索你要仿写的app，点击下载，此时如果你连着iPhone显示的就不是下载而是安装，此时会提示你输入apple id。这里以闲鱼为例：

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-823b3dde37b838b3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-66e188b3358e55fb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
4、选中下载的软件，然后点击上面的那一排按钮中的导出，保存到桌面上。
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-908292ff4068a664.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
在桌面上找到下载好的ipa文件，右键该文件，选择一个解压软件打开该文件，切记不要使用iTunes打开，此时该路径下便会有个文件夹名为项目名称的文件夹。可以导出到桌面然后结归档就好了。
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-166baccabd38113c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
5、把解归档的文件夹进行打开就好了，资源都在里面，随便拿，有时候是乱的需要自己整理。
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-b28a8ed864cc4de3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

以上就是总结好的，神器iTools的巧妙使用。

#### dSYM 文件分析工具

如果项目中使用了友盟统计，对于友盟给出的错误信息统计，比如数组越界却只给出了 **-[__NSArrayM objectAtIndex:]: index 50 beyond bounds [0 .. 39]** 这类错误信息，如下图所示：

![友盟统计](http://upload-images.jianshu.io/upload_images/588630-494ee1a7853b00c4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

遇到这种问题一般会非常苦恼，也不知道项目中哪一个地方数组越界了。

1、什么是 dSYM 文件
`Xcode` 编译项目后，我们会看到一个同名的 `dSYM` 文件，`dSYM` 是保存 16 进制函数地址映射信息的中转文件，我们调试的 `symbols` 都会包含在这个文件中，并且每次编译项目的时候都会生成一个新的 `dSYM` 文件，位于 `/Users/<用户名>/Library/Developer/Xcode/Archives` 目录下，对于每一个发布版本我们都很有必要保存对应的 `Archives` 文件。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-505da99a33a131d3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、dSYM 文件有什么作用
当我们软件 `release` 模式打包或上线后，不会像我们在 `Xcode` 中那样直观的看到用崩溃的错误，这个时候我们就需要分析 `crash report` 文件了，`iOS` 设备中会有日志文件保存我们每个应用出错的函数内存地址，通过 `Xcode` 的 `Organizer` 可以将 `iOS` 设备中的 `DeviceLog` 导出成 `crash` 文件，这个时候我们就可以通过出错的函数地址去查询 `dSYM` 文件中程序对应的函数名和文件名。大前提是我们需要有软件版本对应的 `dSYM` 文件，这也是为什么我们很有必要保存每个发布版本的 `Archives` 文件了。

3、dSYM工具

下载 [**dSYM工具**](https://pan.baidu.com/s/1slzUF1b)
* 从上面图片中，选中任意一个版本的xcarchive文件。
* 将打包发布软件时的xcarchive文件拖入软件窗口内的任意位置(支持多个文件同时拖入，注意：文件名不要包含空格)
* 书错误给出的UUID和工具界面中给出的UUID是否一致。
* 将错误地址输入工具的文本框中，点击分析。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-403abb2541fd10fd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注意：
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-07deb19f074a9721.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1、就是每次 `upload` 发布版本所对应的 `Archives` 文件，直接拖到 `dSYM` 分析工具里面。
2、在 `dSYM` 分析工具里面点击 `Archives` 文件，`UUID` 自动填充。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-2443b41b064d1fab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3、打开统计（我们用的友盟统计），输入 `Slide Address`。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-e82478f47a75f93c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

4、分析，针对项目中的 `Base Address`，逐个分析。

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-4e53978296ee8db4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
5、看到有可能出错的地方，逐个排查。

#### Charles之http、https配置

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-5c8a2583d88afd2b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

一. Charles安装
官网下载安装Charles:[https://www.charlesproxy.com/download/](https://www.charlesproxy.com/download/)
二、http配置
1、查看电脑IP地址
在终端上

       ifconfig en4

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-89950831b7209779.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
或者

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-0a774d1072f66794.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、手机http代理配置
手机必须和电脑连接同一个局域网，点击“设置->无线局域网->选择连接的WiFi”,设置http代理：
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-180b24c2da236bfd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
端口号：8888
注意：端口号随便写。
3、Charles进行http配置

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-408a9827a4b106ca.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-8804c3edf00e8d24.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

以美团返回的数据为例：
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-23f8f4c75256768d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

三、https代理配置
https代理配置必须要安装SSL证书
1、在手机上安装SSL证书
点击 Help -> SSL Proxying -> Install Charles Root Certificate on a Mobile Device
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-3f06155569d7e898.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

点击安装，得到SSL证书安装的地址
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-afbf08a0e9a92e95.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
在手机Safari浏览器输入地址 chls.pro/ssl，出现证书安装页面，点击安装

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-aced7f7c60e025de.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-239ad1c85aa702d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、Charles进行https配置
点击 Proxy -> SSL Proxying Settings...
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-8303a9574e6e5276.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
勾选Enable SSL Proxying，点击Add。以[https://api.weibo.cn](https://api.weibo.cn/)为例，端口号填写443
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-57107c6cfd7da1c3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Paste_Image.png](http://upload-images.jianshu.io/upload_images/588630-e4cb9ec7e55199fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

MAC系统安装软件提示软件已损坏解决办法

如果从第三方渠道下载的`Mac`软件，安装有时候会提示**"XXX软件已损坏，打不开，您应该将它移到废纸篓"**的提示，瞬间头大，仔细想肯定不会是`Mac`软件本身的问题，而是`Mac`系统的一个安全机制问题，按照如下方法操作，即打开安装使用`Mac`软件，再也不用头疼半天，一遍一遍的下载重试。

* 首先需要打开系统偏好设置，选择安全与隐私；
* 然后点击左下角锁形按钮，这时会提示需要输入用户名和密码；
* 选择"任何来源"，然后点击允许来自任何来源，这样设置之后，再重新安装`Mac`软件，如果`Mac`软件本身没有问题，就不会出现"软件已损坏"的提示了。

![image.png](http://upload-images.jianshu.io/upload_images/588630-09d20415e55c1bc0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

针对，`macOS Sierra`系统的说明

若已安装了`macOS Sierra`则有可能会出现从第三方渠道下载安装的`Mac`软件**"XXX软件已损坏，打不开，您应该将它移到废纸篓"**的提示。原因是因为`macOS Sierra`系统屏蔽了任何来源的设置，需要打开"允许任何来源"才能安装。

* 打开终端（按F4启动Launchpad，终端默认在“其他”中）
* 输入代码：`sudo spctl --master-disable`
* 按回车输入自己电脑密码，再次回车。
* 打开系统偏好设置--->安全性与隐私，若显示任何来源，大功告成；

终于解决了这头疼的问题。
