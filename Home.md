先了解一下`RenderObject`的概念.

Flutter的三级 Widget, Element, RenderObject.
Widget和element一一对应, 但是和RenderObejct不是. 一个Widget/Element要么是处理布局关系的, 要么持有负责实际渲染的RenderObject.

setState时:
1. 请求下一帧
   - 标记为 dirty 会添加到 BuildOwner 中的 _dirtyElements列表, BuildOwner会调用window.scheduleFrame()请求engine获取下一帧
   - RenderObject 在 markNeedsPaint  时 会添加到 PipelineOwner 的 `_nodesNeedingPaint` 列表
   - RenderObject 在 markNeedsLayout 时 会添加到 PipelineOwner 的 `_nodesNeedingLayout`列表

2. 获取到下一个Vsync信号后, engine会调用`window.onBeginFrame/onDrawFrame`; `onDrawFrame`中会调用到`PipelineOwner`的方法, 就会处理其内部的`_nodesNeedingPaint`和`_nodesNeedingLayout`列表