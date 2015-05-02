**Inherits from [iOSLibSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJointSliding, a SKPhysicsJoint subclass that allows to connected PhysicsBodies to slide along a defined axis.
  
## Constructor  
**Constructor** (BodyA As iOSLibSKPhysicsBody, BodyB As iOSLibSKPhysicsBody, Anchor As NSPoint, Axis As CGVector): Creates a SKPhysicsJointSliding between BodyA and BodyB with Anchor being the connection point of the bodies in screen coordinates and Axis being the vector defining the direction in which the joint is allowed to slide.  
  
## Properties
**EnableLimits** As Boolean: If True, _LowerDistanceLimit_ and _UpperDistanceLimit_ are used to limit the angle of the pin point. Default False.  
  
**LowerDistanceLimit** As Double: The smallest distance allowed for the sliding joint.   
  
**UpperDistanceLimit** As Double: The largest distance allowed for the sliding joint.   
