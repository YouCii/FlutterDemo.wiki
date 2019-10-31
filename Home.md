先了解一下`RenderObject`的概念.

Flutter的


Element 标记为 dirty 会添加到 BuildOwner 中的 _dirtyElements列表

RenderObject 在 markNeedsPaint  时 会添加到 PipelineOwner 的 _nodesNeedingPaint 列表
RenderObject 在 markNeedsLayout 时 会添加到 PipelineOwner 的 _nodesNeedingLayout列表