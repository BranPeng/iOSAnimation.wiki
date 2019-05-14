Pop是一个动画引擎，用以扩展iOS、OSX的动画类型。相较于iOS、OSX中的基本动画效果，Pop扩展后支持弹簧动画效果与衰减动画效果，你可以用Pop动画引擎来构建出真实的物理交互效果。它的API与Core Animation的API非常类似，使用起来非常容易。Pop动画引擎已经经过了良好的测试，Facebook在 Paper 应用中进行了大量使用。

官方Git地址：https://github.com/facebook/pop

iOS原生的Core Animation框架只提供了linear, ease-in, ease-out和ease-in-ease-out等4种静态动画：

而Pop在Core Animation基础上增加Spring、Decay和Custom 3种动态动画效果：

Spring(弹性)和Decay(衰减)可以让动画变得更灵动，而Custom这更为强大，可以给任何NSObject对象属性添加动画效果(待会有例子介绍)。

所以今天主要讲的就是4个动画效果

* POPBasicAnimation //基础动画
* POPSpringAnimation //弹性动画
* POPDecayAnimation //衰减动画
* POPCustomAnimation //自定义动画

### 使用

POPBasicAnimation

* POPBasicAnimation使用最广泛 提供固定时间间隔的动画(如淡入淡出效果)
let animation = POPBasicAnimation(propertyNamed: kPOPLayerPositionX)
animation.toValue = NSValue(CGPoint: CGPointMake(100, 200))
animation.duration = 2
animation.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionEaseIn)
view.layer.pop_addAnimation(animation, forKey: "positionX")
其实只有3个步骤就能创建一个动画
1.创建对应的动画类型，这里我使用的是kPOPLayerPositionX来控制view的位置
2.设置动画的属性
toValue设置动画的最终值(对应的还有fromValue是设置动画的起始值，不写默认为当前值)
duration设置动画时长
timingFunction是系统预设的动画类型有以下5种：

```
kCAMediaTimingFunctionLinear            线性,即匀速
kCAMediaTimingFunctionEaseIn            先慢后快
kCAMediaTimingFunctionEaseOut           先快后慢
kCAMediaTimingFunctionEaseInEaseOut     先慢后快再慢
kCAMediaTimingFunctionDefault           实际效果是动画中间比较快
```

这里使用的是EaseIn(先慢后快)

3.最后只需把动画add到对应视图的layer就完成，设置了key可以方便删除和修改动画，例如：

[layer pop_removeAnimationForKey:@"positionX"];  
POPSpringAnimation  

* POPSpringAnimation也许是大多数人使用POP的理由 其提供一个类似弹簧一般的动画效果(炫酷!)

```
let animation = POPSpringAnimation(propertyNamed: kPOPLayerScaleXY)
animation!.toValue = NSValue(CGSize: CGSizeMake(5, 5))
animation!.springBounciness = 10 //[0-20] 弹力 越大则震动幅度越大
animation!.springSpeed = 20 //[0-20] 速度 越大则动画结束越快
//以下3个与物理力学模拟相关，没特殊需求不建议使用
//        animation.dynamicsFriction = 0 //拉力
//        animation.dynamicsFriction = 0 //摩擦
//        animation.dynamicsMass = 0 //质量
view.layer.pop_addAnimation(animation, forKey: "scaleXY")
```

POPSpringAnimation是没有duration字段的 其动画持续时间由以上几个参数决定，简单的几个步骤就能实现非常炫酷灵动的效果了

POPDecayAnimation

* POPDecayAnimation提供一个过阻尼效果(其实Spring是一种欠阻尼效果) 可以实现类似UIScrollView的滑动衰减效果(是的 你可以靠它来自己实现一个UIScrollView)

```
let animation = POPDecayAnimation(propertyNamed: kPOPLayerPositionX)
        
 animation.velocity = 200 //速度
 animation.deceleration = 0.998 // 衰减系数(越小则衰减得越快)
        
 //目的状态toValue是通过velocity和deceleration计算，动态得到
        
 view.layer.pop_addAnimation(animation, forKey: "decayPosition")
```

Demo地址：https://github.com/yueyeqi/Facebook-PopExample





