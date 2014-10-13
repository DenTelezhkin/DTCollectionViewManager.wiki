## API quickstart

<table>
<tr><th colspan=2 style="text-align:center;">Key classes</th></tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtcollectionviewcontroller">DTCollectionViewController</a></td>
	<td>Your UIViewController, that presents collectionView, needs to subclass this class. This class implements all UICollectionViewDatasource methods.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtmemorystorage">DTMemoryStorage</a></td>
	<td>Class responsible for holding collectionView models. It is used as a default storage by DTCollectionViewManager.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtcoredatastorage">DTCoreDataStorage</a></td>
	<td>Storage class used to display data, using NSFetchedResultsController.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtsectionmodel">DTSectionModel</a></td>
	<td> Object, representing section in UICollectionView. Basically has three properties - array of objects, headerModel and footerModel.</td>
	</tr>
<tr><th colspan=2 style="text-align:center;">Protocols</th></tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtmodeltransfer">DTModelTransfer</a></td>
	<td> Protocol, which methods are used to transfer model to UICollectionViewCell or UICollectionReusableView subclass, that will be representing it.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtcollectionviewcontrollerevents">DTCollectionViewControllerEvents</a></td>
	<td> Protocol, that is adopted by DTCollectionViewController and allows to react to different DTCollectionViewController events.</td>
	</tr>
<tr><th colspan=2 style="text-align:center;">Convenience classes (optional)</th></tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtcollectionviewcell">DTCollectionViewCell</a></td>
	<td> UICollectionViewCell subclass, conforming to DTModelTransfer protocol. </td>
	</tr>
<tr>
	<td><a href="https://github.com/DenHeadless/DTCollectionViewManager/wiki/API-quickstart#dtcollectionreusableview">DTCollectionReusableView</a></td>
	<td> UICollectionReusableView subclass, conforming to DTModelTransfer protocol. </td>
	</tr>
</table>

## Classes

#### DTCollectionViewController

DTCollectionViewController is responsible for implementing all UICollectionView datasource methods. You call all mapping methods on it to set a relationship between models and cells. It also contains properties to manage animations and presentation styles for UICollectionView. It also implements some of the UISearchBarDelegate methods for you to implement search easily.

Your collection view controllers are required to subclass from DTCollectionViewController. While it may sometimes seem inconvenient, it's actually makes sense, if you think about responsibilities of your view controller. It should only be responsible for displaying content and reacting to user events. If your view controller contains more than just a collection view, it's a good idea to use UIViewController containment to achieve lighter view controllers. You can read more about this concept on [objc.io](http://www.objc.io/issue-1/containment-view-controller.html).

#### DTMemoryStorage
DTMemoryStorage is the default storage for UICollectionView models, provided by DTCollectionViewManager. It automatically manages all your data models in a structure that is similar to array of sections, each containing array of items. You can modify items in storage however you want - add, remove, replace, move or filter. All changes to memory storage will be automatically transferred to DTCollectionViewController, that will update UI accordingly. You can read about all memory storage methods in [DTModelStorage repo](https://github.com/DenHeadless/DTModelStorage/blob/master/README.md#adding-items)

#### DTCoreDataStorage
DTCoreDataStorage provides a convenient way to display collection models, fetched by NSFetchedResultsController. All changes in NSFetchedResultsController are automatically collected and transferred to DTCollectionViewController. 

#### DTSectionModel

Your UICollectionView in a nutshell is an array of sections, each containing array of section items. Section can also have supplementaries. DTSectionModel is an abstraction over this. It contains supplementary models accessors and  array of items. DTSectionModel is used by DTMemoryStorage to store collection items.

## Protocols

#### DTModelTransfer

You register cell, header or footer mapping in DTCollectionViewController. When storage class receives a model to display, DTCollectionViewController instantiates a cell, and provides a cell with a model to display. DTModelTransfer is a protocol, that is adopted by any UICollectionViewCell subclass, that will receive model from DTCollectionViewController. It contains only one required method updateWithModel:. 

#### DTCollectionViewControllerEvents

This protocol is adopted by DTCollectionViewController. Your subclasses can take advantage of this protocol methods to react, when table view contents change. For example, you might want to hide collection view, if it does not contain any items. 

## Convenience

#### DTCollectionViewCell

DTCollectionViewCell is a UICollectionViewCell subclass, that adopts DTModelTransfer protocol. That's literally what it does, you are not required to subclass from it, but it's just convenient, you get DTModelTransfer autocomplete right away =)

#### DTCollectionReusableView

DTCollectionReusableView is a UICollectionReusableView subclass, that adopts DTModelTransfer protocol.