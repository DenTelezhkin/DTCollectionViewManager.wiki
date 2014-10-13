DTCollectionViewManager allows to register mapping between data models and UICollectionViewCells, headers or footers. It also takes care of registering xibs. For example, following code:

```objective-c
[self registerCellClass:[Cell class] forModelClass:[Model class]];
```

will automatically check, if Cell.xib exists in a project. And if it does, it will automatically be registered for UICollectionView. DTCollectionViewManager uses NSStringFromClass to make a reuseIdentifier from cell class. So, for this example, Cell.xib will be registered with "Cell" reuseIdentifier. 

### Supplementary registration

DTCollectionViewManager provides methods for registering supplementaries:

```objective-c
[self registerSupplementaryClass:[HeaderView class] forKind:UICollectionElementKindHeader forModelClass:[HeaderModel class]];
```

There's also a shortcut for UICollectionViewFlowLayout:

```objective-c
[self registerHeaderClass:[HeaderView class] forModelClass:[HeaderModel class]];
```

### Swift

When using NSStringFromClass method in Swift, we get module prefixed name with the following pattern: ModuleName.ClassName. DTCollectionViewManager uses only second part of classname, dropping ModuleName. So, for example, if you had Swift cell subclass called PostCell, you would use PostCell reuseIdentifier, despite NSSStringFromClass would give you "YourTargetModule.PostCell".

### Storyboards

When using storyboard prototype cells, you need to specifically set cell reuseIdentifier. It should be the same as your cell class name. So, if you have PostCell class, reuseIdentifier needs to be "PostCell". The same stands for UICollectionReusableViews aka headers and footers.

### Registering custom XIB

DTCollectionViewController provides methods to register custom xibs for cells, headers or footers. 

```objective-c
[self registerNibNamed:@"Foo" forCellClass:[PostCell class] forModelClass:[Model class]];
```

### Foundation and Swift types

DTCollectionViewManager has support for some Foundation and Swift classes used as models for mapping. For example, you could register NSString as a model for Header.

```objective-c
[self registerHeaderClass:[HeaderView class] forModelClass:[NSString class]];
```

Supported Foundation types:
* NSString / NSMutableString
* NSNumber
* NSArray / NSMutableArray
* NSDictionary / NSMutableDictionary
* NSDate

Supported Swift types:
* String
* Array
* Dictionary
* Any NSNumber counterpart, like Int, Double, Float, etc. 

Keep in mind, that similar types get merged together, so for example String, NSString and NSMutableString are considered a same type, and stored as NSString by DTCollectionViewManager. 