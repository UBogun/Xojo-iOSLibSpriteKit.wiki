**Inherits from [iOSLibSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJointLimit, a SKPhysicsJoint subclass that connects two bodies together like a rope.  
  
## Constructor  
**Constructor** (BodyA As iOSLibSKPhysicsBody, BodyB As iOSLibSKPhysicsBody, AnchorA As NSPoint, AnchorB As NSPoint): Creates a SKPhysicsJointLimit between BodyA and BodyB with AnchorA being the connection point on the first body and AnchorB the one of the sedons respectively. Both points in screen coordinates.  
  
## Property
**MaxLength** As Double: The maximum distance allowed between both anchors.