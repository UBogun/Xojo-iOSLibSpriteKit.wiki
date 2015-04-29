**Inherits from iOSUserControl**  
**Memory leak check: not yet done**  
**Status: See iOSLibSKView**

This is an iOSLibUserControl implementing an iOSLibSKView and interfaces to forward SKScene events directly to it. 
Use this control to display SpriteKit content and manage the behavior of your game.  
Like written, the convenience wrapper will cause some overhead. If speed should be an issue, you can always create a view on your own and handle the events from the objects they stem from. But for most cases this control should be sufficient.  
  
To use, simply drag a iOSLibSKViewer control onto your view.  
This control uses a few subclasses of other classes usually attached to a SKView, namely
* iOSLibSKViewforViewer: A subclass of iOSLibSKView that manages the event forwarding to a SKViewer control and  
* iOSLibSKSceneWithInterface: A subclass of iOSLibSKScene which does exactly the same as above.  
  
The Viewer gives you (rather will give you, this is not completed yet) Xojo conversions for its View and Scene properties. But you can always address these properties directly and handle them on iOS level, making conversions unnecessary. 

Until I finish the other class descriptions, please refer to the iOSLibSKView and iOSLibSKScene documentation for information on properties, methods and events.