**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKConstraint, the iOS native class for constraints attached to a SKSpriteNode.  
You use SKConstraints together with at least one value of iOSLibSKRange, defining the value range for the constraint.  
To be used, a constraint must be added to an iOSLib(Mutable)Array that contains all the constraints added to a node. Once added, its properties cannot be changed except for its _Enabled_ and _ReferenceNode_ properties.  

## Constructors
_There is no single constructur for this class. Too many similar parameters would have meant to create a lot of subclasses. Instead, there is only one iOSLibSKConstraint class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myConstraint As iOSLibSKConstraint = iOSLibSKConstraint.PositionX (myiOSLibSKRange)`   
  
