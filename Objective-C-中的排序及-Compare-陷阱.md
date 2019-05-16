NSString有多个compare相关方法：
```
- (NSComparisonResult)compare:(NSString *)string;
- (NSComparisonResult)compare:(NSString *)string options:(NSStringCompareOptions)mask;
- (NSComparisonResult)compare:(NSString *)string
                      options:(NSStringCompareOptions)mask
                        range:(NSRange)compareRange;
- (NSComparisonResult)compare:(NSString *)string
                      options:(NSStringCompareOptions)mask
                        range:(NSRange)compareRange
                       locale:(id)locale;
```
NSComparisonResult 是定义的一个枚举，定义如下：
```
typedef NS_CLOSED_ENUM(NSInteger, NSComparisonResult) {
    NSOrderedAscending = -1L,
    NSOrderedSame,
    NSOrderedDescending
};
```
其中，NSOrderedSame 表示比较的两个字符串完全一致，同时，在这个枚举中，它的值是 0。
字符串比较在程序中很常见，比如：

```
if ([str1 compare:@"some text"] == NSOrderedSame) {
    // TODO
} else {
    // TODO
}
```
但是，如果如上中的 str1 为 nil，根据 Objective-C 的消息调用规则(方法调用)，对 nil 发送的任何消息，得到的返回都是 nil。这样的情况下，运行时是不会像 C/C++ 那样，出现空指针的非法访问而使得程序强行终止。也就是说，在 Objective-C 下面，即便 str1 为 nil，也不会造成程序崩溃，而是会继续运行。
那么当 str1 为空的时候，[str1 compare:@"some text"] 消息的返回就会为 nil。nil 表示一个空的 Objective-C 对象，实际就是表示一个空指针，而它代表的值就是 0，与 NSOrderedSame 的值相等。如此，回到最前面的 if 语句，如果 str1 为 nil，那么整个语句的值为真。这会给程序造成非常严重的问题，小则逻辑错误，UI 显示错误等，大则会造成数据泄漏等等。。。所以，一旦出现这种情况，还是很严重的。
```
if (str1 != nil && [str1 compare:@"some text"] == NSOrderedSame) {
    // TODO
    
} else {
    // TODO
}
```