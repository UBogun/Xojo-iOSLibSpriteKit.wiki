**Inherits from [iOSLibSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJointLimit, a SKPhysicsJoint subclass that connects two bodies together with a spring. The farther both objects are away from each other, the more force is being applied to bring them back together.  
  
## Constructor  
**Constructor** (BodyA As iOSLibSKPhysicsBody, BodyB As iOSLibSKPhysicsBody, AnchorA As NSPoint, AnchorB As NSPoint): Creates a SKPhysicsJointSpring between BodyA and BodyB with AnchorA being the connection point on the first body and AnchorB the one of the second respectively. Both points in screen coordinates.  
  
## Properties
**Damping** As Double: A Damping factor for the spring's motion.  
  
**Frequency** As Double: The frequency characteristics(??) of the spring. Default 0.0.