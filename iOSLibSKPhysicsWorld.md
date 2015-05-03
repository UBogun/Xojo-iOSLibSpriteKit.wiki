**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: half done.** Joints properties, enumerate and sample field methods not yet implemented.  

This is an implementation of SKPhysicsWorld, which you can see as the PhysicsBody of a Scene in relation to a node – it defines the variables of the world the PhysicsBodies react to. 
  
## Constructor  
_Every iOSLibSKScene creates a PhysicsWorld by default, so there is no constructor._
  
## Properties
**ContactDelegate** As iOSLibSKScene: If you use the implementation of iOSLibSKScene as provided, there is no need for you to change this property. The scene becomes its own delegate on creation.
  
**Gravity** As CGVector: The gravitational vector of your world. By default set to Earth values (0.0; -9.8).  
  
**Speed** As Double: The rate at which the simulation excecutes. Default is 1.0.  
  
## Methods  
**AddJoint** (Joint As iOSLibSKPhysicsJoint): Adds a PhysicsJoint to the world. In order to be effective, joints must be added to the world.  
  
**BodyAlongRay** (startPoint as NSPoint, endPoint as NSPoint) As iOSLibSKPhysicsBody: Gives you the first PhysicsBody that touches a virtual line between both points (in screen coordinates). Does not necessarily have to be the closest body to _startPoint._   
  
**BodyAtPoint** (aPoint As NSPoint): Gives you the first PhysicsBody that contains _aPoint_ (in screen coordinates).    
  
**BodyInRect** (aRect As NSRect): Gives you the first PhysicsBody that intersects _aRect_ (in screen coordinates).   
  
**RemoveAllJoints** (): Removes all PhysicsJoints from the world.  

**RemoveJoint** (Joint As iOSLibSKPhysicsJoint): Removes the PhysicsJoint from the world.  
  

  
 
