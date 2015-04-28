**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: complete**  

This is an implementation of SKScene, the iOS native class for displaying SpriteKit content.  
A SKScene is a subclass of SKNode, which means you can use all the properties and methods inherited from it. 
There is also a _iOSLibSKSCeneWithInterface_ subclass that is meant for use in a _iOSLibSKViewer_.  
  

##Constructors
**Constructor** (aSize As NSSize): Creates a new SKScene with the determined size. This does not have to be the size of the SKView it will be attached to.
  
##Properties
**Anchorpoint** as NSPoint: The lower left corner that is visible at the lower left corner of the SKView the scene is running in. Together with _Size_ Anchorpoint defines the portion of the SKScene that is currently visible.  
  
**BackgroundColor** As iOSLibColor: What the name says.  
  
**Delegate_** As iOSLibDelegate: You will usually not have to worry about this property (that's why it's private) because on Scene creation a delegate is attached automatically to the Scene.  
  
**PhysicsWorld** As iOSLibPhysicsWorld: In contrast to a _PhysicsBody_ attached to a SKNode, a PhysicsWorld that defines general properties of the physics simulation it runs is created automatically whenever a scene is constructed.  
  
**ScaleMode** As SKSceneScaleMode: Gives you 4 possibilities to scale the scene: FillUnproportional, FillProportional (may clip content), FitProportional (no image clipping but maybe letterboxing) and ResizeScene which matches the size of the scene with that of the view.  
  
**Size** As NSSize: Determines, together with _AnchorPoint_, the portion of the scene that is visible in the view.  
  
**View** As iOSLibSKView (read-only): Returns the view the scene is attached to if any.  
  
