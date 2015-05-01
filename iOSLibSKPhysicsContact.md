**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKPhysicsContact, a SpriteKit class that is used for handling information on contacts and collisions between SKPhysicsBodies. 

## Constructors
_There is no constructor despite turning a Ptr to a PhysicsContact. SpriteKit will generate PhysicsContacts, you only need to read them._  
  
## Properties
**BodyA** As iOSLibSKPhysicsBody (read-only): The first body in the contact.    
  
**BodyB** As iOSLibSKPhysicsBody (read-only): The second body in the contact.    
  
**ContactPoint** As NSPoint (read-only): The point in scene coordinates were the contact happened.  
  
**CollisionImpulse** As Double (read-only): The impulse in Newton-seconds how hard both bodies hit each other.  

**ContactNormal** As CGVector (read-only): The normal vector specifying the direction of the collision.