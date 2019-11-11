### UI层级框架

我们都知道，Flutter的UI框架有三级结构：Widget，Element，RenderObject。
Widget和Element一一对应, 但Element并不一定都会持有一个RenderObejct. 
![Element](https://github.com/YouCii/FlutterDemo/blob/master/doc/element.png)
这里我们选择比较简单的`LeafRenderObjectElement`类型自定义一个RenderObject，效果图如下：
![Screen](https://github.com/YouCii/FlutterDemo/blob/master/doc/screen.gif)

### 实现过程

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

### setState时处理:
1. 请求下一帧
   - 标记为 dirty 会添加到 BuildOwner 中的 _dirtyElements列表, BuildOwner会调用window.scheduleFrame()请求engine获取下一帧
   - RenderObject 在 markNeedsPaint  时 会添加到 PipelineOwner 的 `_nodesNeedingPaint` 列表
   - RenderObject 在 markNeedsLayout 时 会添加到 PipelineOwner 的 `_nodesNeedingLayout`列表
2. 获取到下一个Vsync信号后, engine会调用`window.onBeginFrame/onDrawFrame`; `onDrawFrame`中会调用到`PipelineOwner`的方法, 就会处理其内部的`_nodesNeedingPaint`和`_nodesNeedingLayout`列表


#### CustomPaint
因为它是一个Widget，会重建，所以不用像RenderObject一样要考虑暂存state状态然后标记dirty。