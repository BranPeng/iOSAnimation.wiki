图层对象是你用 Core Animation 所做的一切事情的核心。图层管理你 app 的视觉内容，提供视觉内容样式和视觉外观的修改选项。虽然 iOS app 内嵌自动支持图层，但是 OS X 上面的 app 开发者必须在利用图层的性能优势前手动让图层生效。一旦生效，你需要理解如何配置和操作你 app 的图层，来获取你想要的效果。

### 让你的 App 支持 Core Animation

在 iOS 的 app 中， Core Animation 总是自动生效的，并且每个视图是由图层支持的。在 OS X 中，app 必须通过下面的操作来使 Core Animation 生效：
* 与 QuartCore 框架链接（iOS app 只有在明确使用 Core Animation 的时候才必须与该框架链接）
* 通过以下操作来使你的 NSView 对象支持图层：
    * 在你的 nib 文件，使用 View Effects 检查器来使你的视图支持图层。该检查器显示选中视图及子视图的复选框。推荐你尽可能的将你的视图修改为图层支持的视图。
    * 如果你用代码创建的视图，调用视图的 setWantsLayer: 方法传递 YES 来说明该视图应该使用图层。
* 通过上面的任意一种方法都可以创建图层支持的视图。使用图层支持的视图，系统会管理创建底层的图层对象，保持图层的更新。在 OS X 上面，你也可以创建图层托管视图，由此，你的 app 实际会创建和管理底层的图层对象。（你不能在 iOS 上面创建图层托管视图）关于如何创建图层托管视图的更多信息，可参见此处。

### 改变视图关联的图层对象

图层支持的视图默认会创建 CALayer 的实例，多数情况下你不需要去改变图层对象的类型。但，Core Animation 提供了一些不同的图层类，每一个提供的图层类都是很有用处的。选择不同的图层类可能会提高你的代码性能，或者通过简单的方式支持一种指定的内容类型。例如， CATiledLayer 类通过高效的方式用来优化大型图片的显示。

#### 改变视图使用的图层类

你可以通过重写视图的 `layerClass` 方法返回一个不同的类对象，来改变 iOS 上视图使用的图层类。大多数的 iOS 视图创建一个 CALayer 对象，并使用该对象支持存储它的内容。对于你的大多数视图，默认的选择是不错的，你不需要去改变它。但是在某些情况下，你会发现一个不同的图层类是更加合适的。例如，以下几种情况你可能想改变图层类：

  * 你的视图使用 Metal 或者 OpenGL ES 来绘制内容，这种情况下，你应该使用 CAMetalLayer 或者 CAEAGLLayer 对象。
  * 有特定类型的图层对象可以提供更好的性能。
  * 你想使用一些特定的 Core Animation 图层类，例如粒子发射器（particle emitters）或复制器（replicators）。

改变视图的图层类是非常简单的；  
可以参见 例2-1 的例子。你需要做的就是重写 `layerClass` 方法，返回一个你想使用的类对象。显示之前，视图会调用 `layerClass` 方法，使用返回的类创建一个新的图层对象。视图的图层对象一旦被创建，就不可修改。

例 2-1 改变视图的图层类

```
// OC
+ (Class) layerClass {
   return [CAMetalLayer class];
}
// Swift
override class var layerClass: AnyClass {
    return CAMetalLayer.self
}
```

关于图层类的列表和你如何使用它们，可参见[此处](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/SettingUpLayerObjects/SettingUpLayerObjects.html#//apple_ref/doc/uid/TP40004514-CH13-SW25)。

#### 改变 NSView 的图层类

你可以通过重写 NSView 对象的 `makeBackingLayer` 方法来改变它的默认图层类。在该方法里，创建、返回一个你想 AppKit 去用来支持你自定义视图的图层对象。你可能以下情况需要重写该方法：使用类似滚动图层（scrolling）或者平铺图层（tiled layer）的自定义图层。关于图层类的列表和你如何使用它们，可参见[此处](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/SettingUpLayerObjects/SettingUpLayerObjects.html#//apple_ref/doc/uid/TP40004514-CH13-SW25)。

#### 图层托管允许你改变 OS X 上的图层对象

图层托管视图：你自己创建、管理底层的图层的 NSView 对象。如果你想自己控制视图的图层类型，你需要使用图层托管。例如，你可以创建一个图层托管视图，这样你可以分配一个不同的图层类，而不是默认的 CALayer 。你想使用一个单独的视图去管理独立图层的层级结构时，也可以创建图层托管视图。

当你的视图调用 `setLayer:` 方法并且提供了一个图层对象时，AppKit 将不会管理该图层对象。通常，AppKit 会更新视图的图层对象，但对于图层托管的视图，大多数属性不会更新。

为了创建一个图层托管视图，你需要创建自己的图层对象，并在视图在屏幕显示之前将图层和视图关联起来，如例 2-2 中代码所示。为了设置图层对象，你必须调用 `setWantsLayer:` 方法让视图知道它应该使用图层。

例 2-2 创建一个图层托管视图

```
// Create myView...
[myView setWantsLayer:YES];
CATiledLayer *hostedLayer = [CATiledLayer layer];
[myView setLayer:hostedLayer];
// Add myView to a view hierarchy.
```

如果你选择使用图层托管视图，你必须自己设置 contentsScale 属性，并且在合适的时机提供高分辨率的内容。关于高分辨率内容和倍率的更多内容，请参见[此处](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreAnimation_guide/SettingUpLayerObjects/SettingUpLayerObjects.html#//apple_ref/doc/uid/TP40004514-CH13-SW6)。

#### 不同的图层类提供专门的行为

Core Animation 定义了很多标准图层类，这些类都是为某种特定的情况定义使用的。CALayer 是所有图层类对象的父类。它定义了所有图层对象必须支持的行为，且它是图层支持视图默认的图层类型。其它具体图层类可参见表 2-1。

表 2-1 CALayer 的子类和它们的使用

|  类名  |   具体用途  |
|--------|--------|
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
|   CAEmitterLayer   |   用于实现基于核心动画的粒子发射器系统。发射器层对象控制粒子的生成及其来源 |
