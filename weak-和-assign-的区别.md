### weak 是弱引用：
* 用 `weak` 描述修饰或者所引用对象的计数器不会+1，为这种属性设置新值时，设置方法既不保留新值，也不释放旧值，并且会在引用的对象被释放的时候自动被设置为 `nil`，大大避免了野指针访问坏内存引起崩溃的情况。
* 另外 `weak` 还可以用于解决循环引用。

### assign：
* 一般用来修饰基本数据类型，因为基础数据类型一般分配在栈上，栈的内存会由系统自己自动处理，不会造成野指针。
* 也可以用来修饰对象，被assign修饰的对象在释放之后，指针的地址还是存在的，也就是说指针并没有被置为nil，造成野指针。对象一般分配在堆上的某块内存，如果在后续的内存分配中，刚好分到了这块地址，程序就会崩溃掉。

### c++ 模板函数：

### weak 原理概括：
`weak` 表其实是一个 `hash`(哈希)表，`Key` 是所指对象的地址，`Value`是 `weak` 指针指向的地址数组。

```
id objc_initWeak(id *location, id newObj)
{
    if (!newObj) {
        *location = nil;
        return nil;
    }

    return storeWeak<DontHaveOld, DoHaveNew, DoCrashIfDeallocating>
        (location, (objc_object*)newObj);
}
```

查看源码会发现，用 `__weak` 修饰的对象，调用 `objc_initWeak()` 方法完成初始化。
