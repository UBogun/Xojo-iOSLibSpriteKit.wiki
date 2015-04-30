**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: Fairly complete**, 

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
  
_The following constructors have been implemented as shared methods because their parameters are the same:_  
  
**EdgeChain** (Path As iOSLibPath): Creates a new Edge Chain PhysicsBody from Path. Edges have no volume or mass and a _Dynamic_ property of 0. They may only collide with volume-based PhysicsBodies.  
  

  
 
  

