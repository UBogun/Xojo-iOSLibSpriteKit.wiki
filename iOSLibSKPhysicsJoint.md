**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsJoint, the iOS native class for connecting two PhysicsBodies. You will never instantiate a iOSLibSKPhysicsJoint but one if its subclasses.  
  
## Constructors  
_No constructor. This is the base class for the usable subclasses._ 
  
## Properties
**BodyA** As iOSLibSKPhysicsBody: The first of the connected bodies.   
  
**BodyB** As iOSLibSKPhysicsBody: The second of the connected bodies.   
  
**ReactionForce** As CGVector (read-only): The instantaneous reaction force in Newtons currently directed at the anchorpoint.  
  
**ReactionTorque** As Double (read-only): The instantaneous reaction torque in Newton-meters currently directed at the anchorpoint.  