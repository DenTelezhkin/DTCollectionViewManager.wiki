## Swift support

3.0 release introduces full Swift support. Automatic nib registration, swift cells, headers or footers - all this stuff just works as before. There's also support for using some Swift classes and structs as models. These include Array, String, Dictionary, and every NSNumber equivalent Swift provides, such as Int, Double, etc.

## Updating datasource

DTCollectionViewManager automatically animates all changes you make to storage objects. But sometimes you just need to update your datasource without any animations. Perfect example would be pull-to-refresh, using which you just want to replace contents of the current section. Now you can do this with one line of code:

```objective-c
[self.memoryStorage setItems:items forSectionIndex:0];
``` 

The contents of section will be replaced and the collection view will be reloaded automatically.

## Reacting to events

When you are using DTCollectionViewManager, there are actually a lot of events happenning under the hood. And sometimes you might want to react to them. For example, if your collectionView does not contain any items, you might want to hide it, and display some meaningful message. 3.0 release introduces new protocol, DTCollectionViewControllerEvents, that lets you do that. It is adopted by DTCollectionViewController. All methods of this protocol are optional, here's a list of them

```objective-c
- (void)collectionControllerWillUpdateContent;
- (void)collectionControllerDidUpdateContent;

- (void)collectionControllerWillBeginSearch;
- (void)collectionControllerDidEndSearch;
- (void)collectionControllerDidCancelSearch;
``` 

For example above, you would probably wan't to implement collectionControllerDidUpdateContent method on your DTCollectionViewController subclass and check out how many items does your storage contain.

## Developer convenience

I've always tried to make DTCollectionViewManager easy to use. Sometimes changes are small, but i believe every detail matters. Here are some improvements in this area
* Datasource and delegate properties are set automatically, you only need to wire up collectionView outlet
* Additional registration methods provided for UICollectionViewFlowLayout:

```objective-c
- (void)registerHeaderClass:(Class)headerClass forModelClass:(Class)modelClass;
- (void)registerFooterClass:(Class)footerClass forModelClass:(Class)modelClass;

- (void)registerNibNamed:(NSString *)nibName forHeaderClass:(Class)headerClass forModelClass:(Class)modelClass;
- (void)registerNibNamed:(NSString *)nibName forFooterClass:(Class)footerClass forModelClass:(Class)modelClass;
```

There's also now methods to set section header and footer models 
```objective-c
- (void)setSectionHeaderModels:(NSArray *)headerModels;
- (void)setSectionFooterModels:(NSArray *)footerModels;
```

## Documentation

The 3.0 release is by far the most documented release of a framework. Check out [wiki page](https://github.com/DenHeadless/DTCollectionViewManager/wiki) with lots of information on DTCollectionViewManager internals and best practices.

## Road to 3.0

DTCollectionViewManager is constantly evolving project, and jump from 2.0 to 3.0 was not immediate. Here are some of the things you might have missed from 2.0 to 3.0 release.

* Implementing search with DTCollectionViewManager is easy, just call setSearchingBlock:forModelClass: method on self.memoryStorage.
* Reuse identifiers are identical to cell, header or footer class(in both Objective-C and Swift)
* Added ability to register cells, headers and footers with custom xib name