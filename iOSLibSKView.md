**Inherits from [iOSLibView](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibView)**  
**Memory leak check: not yet done**  
**Status: Fairly complete, only PresentScene:Transition is missing because there is no iOSLibSKTransition class yet.**

This is an implementation of SKView, the iOS native class for displaying SpriteKit content.  
You have in general two ways of implementing an iOSLibSKView:  
* You can create one programmatically and attach it to a view or as a subview to another view or
* You can use the iOSLibSKViewer custom control which creates a subclass of it, iOSLibSKViewforView, sets up events and an interface that is used for transmitting the iOSLibSKScene events directly to the control.  
  
Of course, you will get the best performance on iOS level with the first way, but in most cases the latter one should be sufficient and easier to use.  
  
Once you have a SKView, you can attach a Scene to it and get your game running.  

## Constructor
**Constructor** (aFrame as NSRect): Creates a new iOSLibSKView  
    
## Properties
**AllowsTransparency** As Boolean: If False, the view's content is considered to be fully opaque and no background shines through. Default False.
  
**Asynchronous** As Boolean: If False, view updates are synchronized with Core Animation updates. Default True.  
  
**FrameInterval** As Integer: With the (default) value of 1, the engine tries to update the game with the frequency of the screen's refresh rate. With a value of 2, only every other frame is updated and so on.  
  
**IgnoresSiblingOrder** As Boolean: If True, the parent-child-hierarchy in a node is ignored for nodes on the same z layer. Default False.  
  
**Paused** As Boolean: Freezes the scene content if True.  
  
**Scene** As iOSLibSKScene (read-only): Gives you access to the currently displayed scene. To set this property, use the _PresentScene_ method.  
  
**ShouldCullNonVisibleNodes** As Boolean: If you do not manage your nodes life cycle manually, you should set this property to True. After an update the view searches for children outside the views' bounds and removes them automatically.  
  
**ShowsDrawCount** As Boolean: If True, the view will display debug information telling you how many drawing passes it needed to render the view.  
  
**ShowsField** As Boolean: If True, the view will display debug information indicating the effects of Physics fields on the contained objects.  
  
**ShowsFPS** As Boolean: If True, the view displays debug information with the number of frames per seconds it displays currently.  
  
**ShowsNodeCount** As Boolean: If True, the view displays a debug text with the number of nodes it holds currently.  
  
**ShowsPhysics** As Boolean: If True, the view will draw a debug frame around each object showing its PhysicsBody.  
  
**ShowsQuadCount** As Boolean: If True, the view displays a debug text with the number of rectangles it used to render the scene.  
  
## Methods
**ConvertPointFromScene** (APoint as NSPoint) As NSPoint: Converts a point from scene coordinates to view coordinates.  
  
**ConvertPointToScene** (APoint as NSPoint) As NSPoint: Converts a point from view coordinates to scene coordinates.  
  
**PresentScene** (AScene As iOSLibSKSCene, _opt._ Transition As iOSLibSKTransition): Presents the scene in the view with the chosen transition if any.  
  
**TextureFromNode** (ANode as iOSLibSKNode) As iOSLIbSKTexture: Returns a Texture object from a rendered Node. Thos does not have to appear in the current scene.  
**TextureFromNode** (ANode as iOSLibSKNode, Crop as NSRect) As iOSLIbSKTexture: Returns a Texture object from a rendered Node, taking into account only the rectangle you pass which defines coordinates in the node. This node does not have to appear in the current scene.
  
##Shared Methods  
**SpriteKitEnabled**() As Boolean: This does not only return if SpriteKit framework is loaded, it also loads it. So expect it to always return true. This method is used by SpriteKit classes to make sure they do not declare into a non-loaded framework. 
  
##Events
All of the events of an iOSLibView except for DrawRect which has no use here.