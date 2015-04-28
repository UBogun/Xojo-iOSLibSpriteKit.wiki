**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibResponder)**  
**Memory leak check: not yet done**  
**Status: Fairly complete**, only _Constraints_ methods missing because there is no iOSLibSKConstraints class yet.

This is an implementation of SKNode, the iOS native class for SpriteKit content.  
In a SpriteKit app, basically everything shown in a SKView is a node, beginning with the scene itself. Although SKNode carries a lot of properties and methods itself, you will mostly not instantiate one on its own but use one of the many subclasses.  
You will most likely want to address a SKNode by its name property. Please refer to [Apple](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/) for a description of the node tree search language syntax(!)

## Constructors
**Constructor** (): Creates a new, empty iOSLibSKNode.  
  
**Constructor** (SKSFileName As CFStringRef):