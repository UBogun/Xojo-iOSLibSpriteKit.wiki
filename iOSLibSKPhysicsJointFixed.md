**Inherits from [iOSLibSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJointFixed, a SKPhysicsJoint subclass that allows you to connect two SKPhysicsBodies with a fixed connection. It's right, there's only the constructor. 
  
## Constructors  
**Constructor** (BodyA As iOSLibSKPhysicsBody, BodyB As iOSLibSKPhysicsBody, Anchor As NSPoint): Creates a SKPhysicsJointFixed between BodyA and BodyB at Anchor as the connection point in screen coordinates.  