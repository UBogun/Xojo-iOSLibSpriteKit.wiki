**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKConstraint, the iOS native class for constraints attached to a SKSpriteNode.  
You use SKConstraints together with at least one value of iOSLibSKRange, defining the value range for the constraint.  
To be used, a constraint must be added to an iOSLib(Mutable)Array that contains all the constraints added to a node. Once added, its properties cannot be changed except for its _Enabled_ and _ReferenceNode_ properties.  
  
**IMPORTANT** _iOSLibSKConstraints are not available for iOS 7. In case you develop for iOS 7 too, check the `ClassAvailable` shared property first._ 

## Constructors
_There is no single constructor for this class. Too many similar parameters would have meant to create a lot of subclasses. Instead, there is only one iOSLibSKConstraint class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myConstraint As iOSLibSKConstraint = iOSLibSKConstraint.PositionX (myiOSLibSKRange)`   
  
**Distance** (aPoint As NSPoint, Distance As iOSLibSKRange): Returns a constraint that tries to hold the distance to aPoint (in screen coordinates if _ReferenceNode_ is NIL, else in _ReferenceNode_’s coordinates) in a certain range.  
  
**Distance** (aPoint As NSPoint, Node as ioslibsknode,  Distance As iOSLibSKRange): Returns a constraint that tries to hold the distance to a point inside a certain node (in its coordinate system).  
  
**Distance** (Node As iOSLibSKNode, Distance As iOSLibSKRange): Returns a constraint that tries to hold the distance to a target node.  
  
**OrientToNode** (Node As iOSLibSKNode, _opt._ OffsetRadians As iOSLibSKRange): Returns a constraint that forces a node to rotate based on the position of another node. OffsetRadians is added to this calculated angle.  
  
**OrientToPoint** (aPoint As NSPoint, _opt._ Node as iosLibSKNode, _opt._ OffsetRadians As iOSLibSKRange): Returns a constraint that forces a node to rotate based on the certain point. If _Node_ is defined, means a point in another node. _OffsetRadians_ is added to this calculated angle.  
  
**Position** (XRange As iOSLibSKRange, YRange As iOSLibSKRange): Returns a constraint that clamps the node's position inside a certain area.  
  
**PositionX** (XRange As iOSLibSKRange): Returns a constraint that clamps the node's X position inside a certain area.  
  
**PositionY** (YRange As iOSLibSKRange): Returns a constraint that clamps the node's Y position inside a certain area.  
  
**ZRotation** (ZRange As iOSLibSKRange): Returns a constraint that limits the node's rotation angle.  
  
## Properties
**Enabled** As Boolean: A disabled iOSLibSKConstraint will not be processed during a SKScene constraints update.  
  
**ReferenceNode** As iOSLibSKNode: Default is NIL, which means the coordinate system of the node's parent is used to apply the constraint. If another node is specified, the positions are converted into this node's coordinate system.  
  
##Shared Property  
**ClassAvailable** As Boolean (read-only): SKConstraints did not exist before iOS 8. Check this property if you build for iOS 7 too before relying on constraints.
