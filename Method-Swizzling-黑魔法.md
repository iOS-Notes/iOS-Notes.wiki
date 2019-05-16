以下为 [StackOverFlow](https://stackoverflow.com/questions/5339276/what-are-the-dangers-of-method-swizzling-in-objective-c)中给出的7个问题列举：

* Method swizzling is not atomic
* Changes behavior of un-owned code
* Possible naming conflicts
* Swizzling changes the method's arguments
* The order of swizzles matters
* Difficult to understand (looks recursive)
* Difficult to debug

如果多次hook了同一个类的同一个方法，
跟分类重名的表现是一样：表现为无法控制执行的先后顺序，与编译器build的顺序有关，但编译器顺序有不可控性。

Hook了具有继承关系的相同方法。
如果子类并没有重写父类的方法，拿父类的implement去swizzling本来就是错误的行为。