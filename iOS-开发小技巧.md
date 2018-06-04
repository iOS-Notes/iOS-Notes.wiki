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

