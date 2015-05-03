**Inherits from [iOSLibSKEffectNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKEffectNode)**  
**Memory leak check: not yet done**  
**Status: complete**  

This is an implementation of SKScene, the iOS native class for displaying SpriteKit content.  
A SKScene is a subclass of SKNode, which means you can use all the properties and methods inherited from it. 
There is also a _iOSLibSKSCeneWithInterface_ subclass that is meant for use in a _iOSLibSKViewer_.  
  

##Constructors
**Constructor** (aSize As NSSize): Creates a new SKScene with the determined size. This does not have to be the size of the SKView it will be attached to.
  
##Properties
**Anchorpoint** as NSPoint: The lower left corner that is visible at the lower left corner of the SKView the scene is running in. Together with _Size_ Anchorpoint defines the portion of the SKScene that is currently visible.  
  
**BackgroundColor** As iOSLibColor: What the name says. You can cast a Xojo color on it too but must convert the result from iOSLibColor via _BackgroundColor.toColor_.   
  
**Delegate_** As iOSLibDelegate: You will usually not have to worry about this property (that's why it's private) because on Scene creation a delegate is attached automatically to the Scene.  
  
**PhysicsWorld** As iOSLibPhysicsWorld: In contrast to a _PhysicsBody_ attached to a SKNode, a PhysicsWorld that defines general properties of the physics simulation it runs is created automatically whenever a scene is constructed.  
  
**ScaleMode** As SKSceneScaleMode: Gives you 4 possibilities to scale the scene: FillUnproportional, FillProportional (may clip content), FitProportional (no image clipping but maybe letterboxing) and ResizeScene which matches the size of the scene with that of the view.  
  
**Size** As NSSize: Determines, together with _AnchorPoint_, the portion of the scene that is visible in the view.  
  
**View** As iOSLibSKView (read-only): Returns the view the scene is attached to if any.  
  
##Events
**DidApplyConstraints**(): Fires when the view calculated the constraints of its contents.  
  
**DidBeginContact** (Contact as iOSLibPhysicsContact): Fires when two child nodes carrying iOSLibPhysicsBodies with appropriate settings collide. _Contact_ gives you information on them.  
  
**DidChangeSize** (OldSize As NSSize): Fires when the scene resized, forwarding you the previous size.  
  
**DidEndContact** (Contact as iOSLibPhysicsContact): Fires when two child nodes carrying iOSLibPhysicsBodies with appropriate settings lose contact to each other. _Contact_ gives you information on them.  
  
**DidEvaluteActions**(): Fires when the scene calculated the actions attached to its children.  
  
**DidFinishUpdate**(): Fires when the scene has updated its visual representation.  
  
**DidMoveToView** (View As iOSLibSKView): Fires when the scene was attached to a view.  
  
**DidSimulatePhysics**(): Fires when the scene calculated the physics on its children.  
  
**SceneUpdate** (CurrentTime As Double): This event fires once per frame, as long as the scene is presented in a view and not paused. CurrentTime gives you the system time. It is the first event that is called during a scene update and ideal for timed actions – you can calculate the passed time and with that simulate a timer that runs synchronous with your screen updates.  
  
**WillMoveFromView** (View As iOSLibSKView): Fires when the Scene will leave the view.