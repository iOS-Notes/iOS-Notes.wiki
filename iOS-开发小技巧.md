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

### imagView的UIContentMode的显示方式

![](https://github.com/iOS-Advanced/iOS-Advanced/blob/master/resource/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-02-24%2015.37.50.png)

### 九宫格常用的宏

demo地址：https://github.com/iOS-Advanced/iOS-Advanced/tree/master/sourcecode/SudokuDemo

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
