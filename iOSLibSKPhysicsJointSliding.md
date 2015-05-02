**Inherits from [iOSLibSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJointSliding, a SKPhysicsJoint subclass that allows to connected PhysicsBodies to slide along a defined axis.
  
## Constructor  
**Constructor** (BodyA As iOSLibSKPhysicsBody, BodyB As iOSLibSKPhysicsBody, Anchor As NSPoint, Axis As CGVector): Creates a SKPhysicsJointSliding between BodyA and BodyB with Anchor being the connection point of the bodies in screen coordinates and Axis being the vector defining the direction in which the joint is allowed to slide.  
  
## Properties
**MaxLength** As Double: The maximum distance allowed between both anchors.