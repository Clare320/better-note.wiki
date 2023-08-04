# 布局
## UICollectionView首次加载cell时，cell高度为0，此时与cell内部UI布局约束冲突，打印约束警告。
可以设置警告约束的优先级来取消警告，设置`.priority`为`high`。