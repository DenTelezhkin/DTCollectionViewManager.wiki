DTCollectionViewManager adds several methods to DTMemoryStorage, that are specific to UICollectionView. 

## Moving sections and items

Two methods are provided 
```objective-c
-(void)moveCollectionItemAtIndexPath:(NSIndexPath *)sourceIndexPath
                         toIndexPath:(NSIndexPath *)destinationIndexPath;
-(void)moveCollectionViewSection:(NSInteger)fromSection toSection:(NSInteger)toSection;
```

Changes will be automatically animated.
