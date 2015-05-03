**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKConstraint, the iOS native class for constraints attached to a SKSpriteNode.  
You use SKConstraints together with at least one value of iOSLibSKRange, defining the value range for the constraint.  
To be used, a constraint must be added to an iOSLib(Mutable)Array that contains all the constraints added to a node. Once added, its properties cannot be changed except for its _Enabled_ and _ReferenceNode_ properties.  
  
**IMPORTANT** _iOSLibSKConstraints are not available for iOS 7. In case you develop for iOS 7 too, check the `ClassAvailable` shared property first._ 

## Constructors
_There is no single constructur for this class. Too many similar parameters would have meant to create a lot of subclasses. Instead, there is only one iOSLibSKConstraint class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myConstraint As iOSLibSKConstraint = iOSLibSKConstraint.PositionX (myiOSLibSKRange)`   
  
**Distance** (aPoint As NSPoint, Distance As iOSLibSKRange): Returns a constraint that tries to hold the distance to aPoint (in screen coordinates if _ReferenceNode_ is NIL, else in _ReferenceNode_’s coordinates) in a certain range.  
  
**Distance** (aPoint As NSPoint, Node as ioslibsknode,  Distance As iOSLibSKRange): Returns a constraint that tries to hold the distance to a point inside a certain node 