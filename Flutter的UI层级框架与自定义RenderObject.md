### UI层级框架

我们都知道，Flutter的UI框架有三级结构：Widget，Element，RenderObject。Element作为中间层负责维护整个布局的创建和更新，Widget和Element一一对应，但Element并不一定都会持有一个RenderObejct。
![Element](https://github.com/YouCii/FlutterDemo/blob/master/doc/element.png)
这里我选择比较简单的`LeafRenderObjectElement`类型自定义了一个RenderObject，效果图如下：
![Screen](https://github.com/YouCii/FlutterDemo/blob/master/doc/screen.gif)

### 实现过程
需要重写Widget，Element，RenderObject三部分：
##### SixStarWidget
```dart
class SixStarWidget extends LeafRenderObjectWidget {
  final Color _paintColor;
  final double _starSize;

  SixStarWidget(this._paintColor, this._starSize);

  @override
  LeafRenderObjectElement createElement() {
    return SixStarElement(this);
  }

  @override
  RenderObject createRenderObject(BuildContext context) {
    return SixStarObject(_paintColor, _starSize);
  }

  /// 在widget重建时会执行此方法
  /// 这里的renderObject是复用的，如果这里不更新RenderObject, 那么UI不会改变
  @override
  void updateRenderObject(BuildContext context, SixStarObject renderObject) {
    renderObject
      ..paintColor = _paintColor
      ..starSize = _starSize;
  }
}
```
##### SixStarElement
```dart
/// 叶子节点
class SixStarElement extends LeafRenderObjectElement {
  SixStarElement(LeafRenderObjectWidget widget) : super(widget);
}
```
##### SixStarObject
根据`RenderObject`的注释，如果没有特殊要求，应该用`RenderBox`替换`RenderObject`，因为`RenderObject`没有定义坐标系以及各类布局规则，实现布局绘制较为复杂，除非不想使用直角坐标系，否则不建议直接重写它。

代码比较长，[请戳这里查看](https://github.com/YouCii/FlutterDemo/blob/master/lib/widgets/render/SixStarObject.dart)

### UI更新时的处理流程
为什么重写上面的方法就可以实现布局的更新呢？这里整理一下setState时的处理流程，分为两部分：
1. setState时
   - `_element.markNeedsBuild()`把element标记为dirty；
   - 调用`BuildOwner.scheduleBuildFor(element)`, 把element添加到dirty列表中：_dirtyElements.add(element)
   - element执行rebuild，执行`widget.updateRenderObject`
   - RenderObject 在 markNeedsPaint  时 会添加到 PipelineOwner 的 `_nodesNeedingPaint` 列表
   - RenderObject 在 markNeedsLayout 时 会添加到 PipelineOwner 的 `_nodesNeedingLayout`列表
2. 获取到下一个Vsync信号后, 作为承接flutter-engine和flutter-layer桥梁的`RendererBinding`会在其内部方法中执行`PipelineOwner`的更新：
    ```dart
    @protected
    void drawFrame() {
      assert(renderView != null);
      pipelineOwner.flushLayout(); // _nodesNeedingPaint列表
      pipelineOwner.flushCompositingBits();
      pipelineOwner.flushPaint(); // _nodesNeedingLayout列表
      renderView.compositeFrame(); // this sends the bits to the GPU
      pipelineOwner.flushSemantics(); // this also sends the semantics to the OS.
    }
    ```

#### CustomPaint
这种方式也是重写三层结构的封装：
- `CustomPaint`是`SingleChildRenderObjectWidget`
- `Element`是`LeafRenderObjectElement`
-`RenderObject`是`RenderCustomPaint`。

[实现代码请戳这里](https://github.com/YouCii/FlutterDemo/blob/master/lib/widgets/render/SixStarPaint.dart)

`CustomPaint`的一个很大优势在于它是一个会自动重建的Widget，所以不用像RenderObject一样要考虑暂存属性，处理繁琐的标记dirty以及更新操作等。一般情况下，使用`CustomPaint`自定义widget是更好地选择。