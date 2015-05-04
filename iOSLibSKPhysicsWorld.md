**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: almost done.** samplefield methods not yet implemented because there are no fields yet.  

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
  
**RunBlockOnBodiesAlongRay** (startPoint as NSPoint, endPoint as NSPoint, Block As iOSBlock): Instead of calling the _BodiesAlongRay_ Method, evaluating its result and performing some processing on its contents, you can automate this function and have a custom block perform on the contents via system. I have provided two currently useless templates for you which you can subclass or modify for your needs: _RunBlockRayTemplate64Bit_ and _RunBlockRayTemplate32Bit_. Please take care to set up both.  
  
**RunBlockOnBodiesAtPoint** (aPoint as NSPoint, block as iosblock): Same as above, only for all bodies found to contain aPoint in screen coordinates. Here you need only one block whose template is the same for the next class too: _RunBlockPointRectTemplate_.  
  
**RunBlockOnBodiesInRect** (aRect as NSRect, block as iosblock): Same as above, only for all PhysicsBodies in a rectangle on the screen.

**SampleFields** (Position As Vector_Float3) As Vector_Float3: Samples all of the field nodes in the scene and returns the summation of their forces at that point. It is a bit confusing here is a 3 float vector being used for a position – its z value is ignored just like in the return value. Therefore there's a conversion property here too:
  
**Samplefields** (Position As NSPoint) As iOSLibCGVector: Exactly like above.
 