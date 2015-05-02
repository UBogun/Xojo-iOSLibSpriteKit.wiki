**Inherits from [iOSLibSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJointPin, a SKPhysicsJoint subclass that connects two bodies with a pin-like connection, which means, they can rotate around the anchor point as if pinned together.  
  
## Constructor  
**Constructor** (BodyA As iOSLibSKPhysicsBody, BodyB As iOSLibSKPhysicsBody, Anchor As NSPoint): Creates a SKPhysicsJointPin between BodyA and BodyB with Anchor being the connection point in screen coordinates.  
  
## Properties
**EnableLimits** As Boolean: If True, _LowerAngleLimit_ and _UpperAngleLimit_ are used to limit the angle of the pin point. Default False.  
  
**FrictionTorque** As Double: The resistance of the pin against rotation. Ranges between 0.0 and 1.0. Default 0.0.
  
**LowerAngleLimit** As Double: The smallest angle allowed for the pin in radians. _Remember there's a _DegreesToRadians_ module method in iOSLib if you prefer to enter degrees.  
  
**UpperAngleLimit** As Double: The largest angle allowed for the pin in radians.  
