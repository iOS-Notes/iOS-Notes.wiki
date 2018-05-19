面试题：autorelease对象什么时候释放。

**`autorelease`的本质就是延迟调用`release`方法** \n
在`MRC`的环境下，可以通过调用`[obj autorelease]`来延迟释放内存； \n
在`ARC`的环境下，当我们创建一个对象，会将对象添加到当前的`autoreleasepool`中，当`autoreleasepool`销毁时，会对`autoreleasepool`里面的所有对象做一次`release`操作。 \n
在没有手动加入`autoreleasepool`的情况下，`autorelease`对象是在当前的`runloop`迭代结束时释放的，而它能够释放的原因是**系统在每个`runloop`迭代中都加入了自动释放池`push`和`pop`**。

当`autoreleasepool`销毁时，在调用堆栈中可以发现，系统调用了`-[NSAutoreleasePool release]`方法，这个方法最终通过调用`AutoreleasePoolPage::pop(void *)`函数来负责对`autoreleasepoo`l中的`autorelease`对象执行`release`操作。