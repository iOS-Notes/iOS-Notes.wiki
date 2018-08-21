# 事件处理

* 发生触摸事件后，系统会将该事件加入到一个由 UIApplication 管理的事件队列中，为什么是队列而不是栈？因为队列的特点是 FIFO，即先进先出，先产生的事件优先处理，所以把事件添加到队列。
* UIApplication 会从事件队列中取出最前面的事件，并将事件分发下去以便处理，通常先发送事件给应用程序的主窗口 keyWindow。
* 主窗口 keyWindow 会在视图层次结构中找到一个最合适的视图来处理触摸事件，这也是整个事件处理过程的第一步，找到合适的视图控件后，就会调用视图控件的touches 方法来作具体的事件处理。

# 事件的传递

* 触摸事件的传递是从父控件传递到子控件
* 也就是UIApplication->window->寻找处理事件最合适的view。

注意：如果父控件不能接受触摸事件，那么子控件就不可能接收到触摸事件。

# UIView 不能接收触摸事件的三种情况：

* 不允许交互：userInteractionEnabled = NO
* 隐藏：如果把父控件隐藏，那么子控件也会隐藏，隐藏的控件不能接受事件
* 透明度：如果设置一个控件的透明度<0.01，会直接影响子控件的透明度。alpha：0.0~0.01为透明。

注意：默认 UIImageView 不能接受触摸事件，因为不允许交互，即 userInteractionEnabled = NO。所以如果希望 UIImageView 可以交互，需要设置 UIImageView 的 userInteractionEnabled = YES。

# 如何找到最合适的控件来处理事件？

* 首先判断主窗口 keyWindow 自己是否能接受触摸事件。
* 触摸点是否在自己身上。
* 从后往前遍历子控件数组(遍历自己的子控件只是为了寻找出来最合适的view)，重复前面的两个步骤(传递事件给子控件：1、判断子控件能否接受事件；2、点在不在子控件上)。
* 如果没有符合条件的子控件，那么就认为自己最合适处理。

# hitTest:withEvent:方法

控件通过重写 hitTest:withEvent: 方法，寻找并返回最合适的 view (能够响应事件的那个最合适的view)。

注意：
* 不管这个控件能不能处理事件，也不管触摸点在不在这个控件上，事件都会先传递给这个控件，随后再调用 hitTest:withEvent: 方法。
* 如果 hitTest:withEvent: 方法中返回 nil，那么调用该方法的控件本身和其子控件都不是最合适的 view，也就是在自己身上没有找到更合适的 view。那么最合适的 view 就是该控件的父控件。

事件传递给窗口或控件的后，就调用 hitTest:withEvent: 方法寻找更合适的 view。所以先传递事件，再根据事件是否在自己身上能找到更合适的 view。不管子控件是不是最合适的 view，系统默认都要先把事件传递给子控件，然后调用子控件自己的 hitTest:withEvent: 方法验证后才能确认有没有更合适的 view。即便父控件是最合适的 view 了，子控件的 hitTest:withEvent: 方法还是会调用，不然怎么知道有没有更合适的。即，如果确定最终父控件是最合适的view，那么该父控件的子控件的hitTest:withEvent:方法也是会被调用的。

注意：在 hitTest:withEvent: 方法中返回 self 有时候会出现问题：当遍历子控件时，如果触摸点不在子控件A上而是在子控件B上，要求返回子控件A作为最合适的view，如果在 hitTest:withEvent: 方法中返回 self 可能会导致还没有来得及遍历A自己，就有可能已经遍历了点真正所在的view，也就是B。这就导致了返回的不是自己而是触摸点真正所在的 view。所以还是**建议在父控件的 hitTest:withEvent: 中返回子控件作为最合适的 view**。

# 在 hitTest:withEvent: 方法中返回 nil 的含义：
在 hitTest:withEvent: 方法中返回 nil 的意思是调用当前 hitTest:withEvent: 方法的 view 不是合适的 view，子控件也不是合适的 view，如果同级的兄弟控件也没有合适的 view，那么最合适的 view 就是父控件。

# pointInside:withEvent: 方法

pointInside:withEvent: 方法判断子控件的点在不在当前 view 上（方法调用者的坐标系上）如果返回YES，代表点在方法调用者的坐标系上；返回 NO 代表点不在方法调用者的坐标系上，那么方法调用者也就不能处理事件。

# 响应者链的事件传递过程:

* 如果当前 view 是控制器的 view，那么控制器就是上一个响应者，事件就传递给控制器；如果当前 view 不是控制器的 view，那么父视图就是当前 view 的上一个响应者，事件就传递给它的父视图
* 在视图层次结构的最顶级视图，如果也不能处理收到的事件或消息，则其将事件或消息传递给 window 对象进行处理
* 如果 window 对象也不处理，则其将事件或消息传递给 UIApplication 对象
* 如果 UIApplication 也不能处理该事件或消息，则将其丢弃。
