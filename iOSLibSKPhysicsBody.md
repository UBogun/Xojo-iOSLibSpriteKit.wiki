**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete** 

This is an implementation of SKPhysicsBody, the iOS native class for adding physics and collision interactivity to SKNodes. You will need to attach a physics body to a node whenever you want one of these features for it.  
  
## Constructors  
**Constructor** (ASize As NSSize, _opt._ Center As NSPoint): Use this constructor to create a rectangular PhysicsBody to a node. If you pass a NSPoint value too (in the dimensions (0.0;0.0) – (1.0; 1.0), the _Center_ of the rectangle is set accordingly.  
  
**Constructor** (Node As iOSLibSKNode): Shortcut to calling Constructor(Node.Frame.Size_)  
  
**Constructor** (iOSLibArray Of iOSLibSKPhysicsBody): Say that you have created a complex node with a lot of children, each having a PhysicsBody on its own. With this constructor you create a single PhysicsBody, so that any force applied to it influences the complete structure. The bodies do not have to be visibly connected, which means objects can pass through them without touching and therefore influencing them.  
_Please note that `iOSLibMutableArray` carries an `ObjectArray` shared method to which you can pass a comma-separated list of iOSLibGeneralObjects._  
  
**Constructor** (Polygon As iOSLibCGPath): Creates a polygon-shaped Physicsbody from the path you send to this method.  
  
**Constructor** (Radius As Double, _opt._ Center As NSPoint): Creates a circular PhysicsBody and moves the Point in Node coordinates if you supply one.  
  
**Constructor** (Texture As iOSLibSKTexture, _opt._ Size As NSSize): If you want a PhysicsBody that very closely resembles the shape of a texture, use this constructor. (Almost) All non-transparent texels of the texture are converted to the shape, with the optional _Size_ parameter giving you the possibility to resize the PhysicsBody.  
  
**Constructor** (Texture As iOSLibSKTexture, AlphaTreshold As Single, _opt._ Size As NSSize): Same as above, but takes only this texels into account that have an alpha value above the Threshold.  
  
_The following constructors have been implemented as shared methods because their parameters are the same and they create special kinds of PhysicsBodies: Edges:_  
**Edges have no volume or mass and a _Dynamic_ property of 0. They may only collide with volume-based PhysicsBodies.**    
  
**EdgeChain** (Path As iOSLibPath): Creates a new Edge Chain PhysicsBody from Path. 
  
**EdgeLoop** (Path As iosLibCGPath): The same as above. The difference is an EdgeLoop gets closed automatically if you didn't.  
  
**EdgeLoop** (Rect As NSRect): Creates a Rectangular EdgeLoop the size you provided.  
  
**EdgeLoop** (Point1 As NSPoint, Point2 As NSPoint): Creates an EdgeLoop that connects two points.  
  
## Properties
**AffectedByGravity** As Boolean: If true, the PhysicsBody is affected by the PhysicsWorld's gravity and gravitational forces of other PhysicsFields. Default True.  
  
**AllContactedBodies** As iOSLibArray Of iOSLibSKPhysicsBody (read-only): An array of all the PhysicsBodies the Body has currently contact with. See _ContactTestBitMask_.  
  
**AllowsRotation** As Boolean: If True, the Body is subject to angular forces and impulses applied to it. Default True. _Ignored on Edge-based PhysicsBodies._  
  
**AngularDamping** As Double: Simulates fluid or air-friction forces on the body. Ranges between 0 (no damping) and 1.0 (full damping). Default is 0.1.  
  
**AngularVelocity** As Double: The angular speed of the Body in radians per seconds.  
  
**Area** As Double (read-only): The area covered by the PhysicsBody in square meter.  
  
**CategoryBitMask** As UInt32: With this value you define the category class(es) the PhysicsBody belongs to. They are being used for Contact- and Collision tests. As an example:  
_Somewhere in your project, define object categories as constants with binary values, like_  
`Const BackgroundObject As Uint32 = 1  
Const PlayerSprite As Uint32 = 2  
Const EnemySprite As UInt32 = 4  
Const BulletSprite As UInt32 = 8` _and so on._  
  
_When you define your PhysicsBody, assign the CategoryBitMask one or more classes by or'ing them:_  
`myPhysicsBody.CategoryBitMask = EnemySprite Or BulletSprite` _ which would create a PhysicsBody that belongs to the EnemySprite and to the BulletSprite class.  
  
**Charge** As Double: An electrical charge used by electromagnetic field simulations.  
  
**CollisionBitMask** As UInt32: Like written under _CategoryBitMask_, use this value to determine CategoryBitMask values for other PhysicsBodies. Only collisions from bodies with appropriate values will be registered.  
  
**ContactTestBitMask** As UInt32: Like above, but used to register contacts with classes of bodies that have an appropriate BitMask value.  
  
**Density** As Double: The density of the object in kilograms per square meter. Connected to _Mass_. Default 1.0. 
  
**Dynamic** As Boolean: If True, the body is moved by the physics simulation. Default True.  
  
**FieldBitMask** As UInt32: Like the BitMasks above, but used to register which kinds of Physics Fields can exert forces on the body.    
  
**Friction** As Double: The roughness of the surface which applies a frictional force to bodies in contact with this one. Must be between 0.0 and 1.0. Default is 0.2.  
  
**Joints** As iOSLibArray Of iOSLibSKPhysicsJoints (read-only): An array of the joints that were added to the body.  
  
**LinearDamping** As Double: Simulates fluid or air-friction forces on the body. Ranges between 0 (no damping) and 1.0 (full damping). Default is 0.1.  
  
**Mass** As Double: The mass of the body in kilograms. Interacts with _Density_ and _Area_.  
  
**Node** As iOSLibSKNode (read-only): The node the body is connected to.  
  
**Pinned** As Boolean: If True, the node's position is fixed relative to its parent. It can still interact by rotation in response to contact with other bodies. 
  
**PreciseCollisionDetection** As Boolean: For fast moving objects, you should set this property to True so you don't miss any collisions. Will increase resource consumption of the app. Default False.   
  
**Resting** As Boolean: Is automatically set to true if the object is at rest.  
  
**Restitution** As Double: The bounciness of the body. Determines how much energy the body loses when it bounces off another object. Must be between 0.0 and 1.0. Default is 0.2.  
  
**Velocity** As CGVector: The movement vector of the body in meters per second.  
  
## Methods  
**ApplyAngularImpulse** (Impulse As Double): Applies an impulse (in Newton-seconds) that imparts angular momentum to the body.  
  
**ApplyForce** (Vector as CGVector, _opt._ atPoint As NSPoint): Applies a force (measured in Newtons) to the PhysicsBody. If you define _atPoint_ in scene coordinates, at that point, in the other case at its center.  
  
**ApplyImpulse** (Impulse As CGVector, _opt._ atPoint As NSPoint): Applies an impulse (in Newton-seconds) with an optional atPoint in scene coordinates.  
  
**ApplyTorque** (Torque As Double): Applies an angular acceleration of the body without causing linear acceleration.
  
