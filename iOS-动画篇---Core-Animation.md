### 声明

该篇文章的内容参考自 iOS核心动画高级技巧 一文，非常感谢其作者和中文版的作者，让我能够相对系统的学习 CoreAnimation 的知识，我受益匪浅，再次感谢。

如果有兴趣的小伙伴可以访问其网站，详细的，完整的学习 CoreAnimation。

### CAAnimation 篇

CAAnimation 是一个抽象动画类。 遵循着 CAMediaTiming 和 CAAciotn 两个协议。 要为 Core Animation 图层或 Scene Kit 对象设置动画，请创建其子类 CABasicAnimation，CAKeyframeAnimation，CAAnimationGroup 或 CATransition 的实例。Core Animation 可以用在 Mac OS X 和 iOS 平台。Core Animation 的动画执行过程都是在后台操作的，不会阻塞主线程。

**隐式动画**

当你改变 CALayer 的一个可做动画的属性，它并不会立刻在屏幕上呈现出来，而是从先前的值平滑过渡到新值。典型的例子就是改变图层的背景填充色。

示例：

假如我们现在有一个图层，那我们在点击屏幕时尝试去改变此图层的背景填充色。

```
-(void)touchesEnded:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{
    // 生成随机颜色
    CGFloat red = arc4random() / (CGFloat)INT_MAX;
    CGFloat green = arc4random() / (CGFloat)INT_MAX;
    CGFloat blue = arc4random() / (CGFloat)INT_MAX;
    self.colorLayer.backgroundColor = [UIColor colorWithRed:red green:green blue:blue alpha:1.0].CGColor;
}
```

我们可以看到，但我们点击屏幕以改变图层的背景时，视图从旧的背景逐渐地过度到了新值。在这过程中，我们没有做其他额外的操作，这种自行完成的平滑过渡动画就是隐式动画。

*** 事务**

那么这一过程时如何完成的呢？实际上动画是由当前事务来完成的，事务是什么？事务是 Core Animation 用来包含一系列属性动画集合的机制，你可以设置动画的执行时间等，这些动画的图层属性新值的设置都不会立刻发生变化，而是当事务提交时由 run loop 自动开始。

事务是通过 CATransaction 类来管理。该类没有属性或者实例方法，因此你不能创建它，但是你可以通过 `+begin` 和 `commit` 来将当前属性设置分别进行入栈和出栈操作。

任何可以做动画的图层属性都会添加到栈顶的事务，你可以通过 `+setAnimationDuration:` 方法来设置当前事务的动画时间，如果不进行设置，默认的时间是0.25s。

我们现在来显示的完成上一个例子中的动画，并将动画时间延长。

```
-(void)touchesEnded:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{
    // 开始一个动画事务
    [CATransaction begin];
    // 设置动画的执行时间
    [CATransaction setAnimationDuration:1.0];
    // 生成颜色，作为动画的变化新值
    CGFloat red = arc4random() / (CGFloat)INT_MAX;
    CGFloat green = arc4random() / (CGFloat)INT_MAX;
    CGFloat blue = arc4random() / (CGFloat)INT_MAX;
    self.colorLayer.backgroundColor = [UIColor colorWithRed:red green:green blue:blue alpha:1.0].CGColor;
    // 提交动画事务
    [CATransaction commit];
}
```

我们可以看到图层的动画效果依旧没变，但是渐变的时间明显变长了很多。从代码上看，我们仅仅将图层需要改变的属性加到 `+begin` 和 `commit` 之间，并为此事务设置了一个时间。

如果你使用过 UIView 的动画，那么应该使用过 `+beginAnimations:context:` 和 `+commitAnimations`，实际上这两个都是对 `CATransaction` 的封装，其所做动画都是由 `CATransaction` 完成的。

* 完成回调