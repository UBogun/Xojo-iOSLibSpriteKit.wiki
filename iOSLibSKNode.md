**Inherits from [iOSLibResponder](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibResponder)**  
**Memory leak check: not yet done**  
**Status: Fairly complete**

This is an implementation of SKNode, the iOS native class for SpriteKit content.  
In a SpriteKit app, basically everything shown in a SKView is a node, beginning with the scene itself. Although SKNode carries a lot of properties and methods itself, you will mostly not instantiate one on its own but use one of the many subclasses.  
You will most likely want to address a SKNode by its name property. Please refer to [Apple](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/) for a description of the node tree search language syntax(!)

## Constructors
**Constructor** (): Creates a new, empty iOSLibSKNode.  
  
**Constructor** (SKSFileName As CFStringRef): This loads in theory a new node by loading an .SKS archive file you created with XCode that you dragged or copied into your project. I could not text this method yet and would be grateful for feedback!  
  
## Properties
** AccumulatedFrame** As NSRect (read-only): Gives you the frame that contains the node’s plus all its subnode's frames rectangles.  
  
**Children** As iOSlibArray (read-only): An array of all the subnodes of this node.  
  
**ExecutesActions** As Boolean (read-only): True if the node is currently performing any actions.

**Frame** As NSRect (read-only): The frame of the node's content in the parent's coordinates without the subnodes' frames.
  