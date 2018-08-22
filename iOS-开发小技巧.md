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
