### POP框架介绍

架构知识了解下就行

POP 目前由四部分组成：1. Animations；2. Engine；3. Utility；4. WebCore。

![](https://upload-images.jianshu.io/upload_images/2461501-a5b8a6b0741a7097.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000/format/webp)

POP 动画极为流畅，其秘密就在于这个 Engine 中的POPAnimator 里，POP 通过 ==**CADisplayLink**== 高达 60 FPS 的特性，打造了一个游戏级的动画引擎。

CADisplayLink 是类似 NSTimer 的定时器，不同之处在于，NSTimer 用于我们定义任务的执行周期、资料的更新周期，他的执行受到 CPU 的阻塞影响，而 CADisplayLink 则用于定义画面的重绘、动画的演变，他的执行基于 frames 的间隔。

通过 CADisplayLink，Apple 允许你将 App 的重绘速度设定到和屏幕刷新频率一致，由此你可以获得非常流畅的交互动画，这项技术的应用在游戏中非常常见，著名的 Cocos-2D 也应用了这个重要的技术。

WebCore 里包含了一些从 Apple 的开源的网页渲染引擎里拿出的源文件，与 Utility 里的组件一并，提供了 POP 的各项复杂计算的基本支持。

由此通过 Engine、Utility、WebCore 三个基石，打造了Animations。

==POPAnimation 有着和 CALayer 非常相似的 API。用法基本上相同==

### 基本动画

![](https://upload-images.jianshu.io/upload_images/2461501-6815e02acc0ca0e7.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/628/format/webp)

1.Spring Animation 弹性效果
    
*     Bounciness 反弹－影响动画作用的参数的变化幅度
*     Speed 速度
*     Tension 拉力－影响回弹力度以及速度
*     Friction 摩擦力－如果开启，动画会不断重复，幅度逐渐削弱，直到停止。
*     Mass 质量－细微的影响动画的回弹力度以及速度