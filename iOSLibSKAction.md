**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: Fairly complete**, 

This is an implementation of SKAction, the iOS native class for actions attached to s SKSpriteNode.  
As the name suggests, this is where the action goes, on the GPU, and highly customizable.
In general, you do not have to use SKAction objects and can program your sprite animations during one of the several Scene events by hand. SKactions, on the other hand, can free you from timer handling and can be very comfortable, because you can save them on a node and call them later again by their name.

## Constructors
_There is no single constructur for this class. Too many similar parameters would have meant to create a lot of subclasses, and we already have that many Node subclasses!. Instead, there is only one iOSLibSKAction class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myAction As iOSLibSKAction = iOSLibSKAction.FadeIn (FadeInTime)`   
  
**AnimateWithTextures** (Textures As iOSLibArray of iOSLibSKTexture, TimePerFrame As Double, _opt._ Resize As Boolean, _opt._ Restore As Boolean): This animation loops the texture of the node once through the array, pausing TimePerFrame seconds between each. Reversible.  
If _Resize_ Is True, the node is resized to match each texture's size. If no, the sprite size remains constant.  
If _Restore_ is True, the sprite is returned to the texture it carried before the animation started.  
_Please note that ìOSLibArray`carries a `TextureArray`shared method which you can pass a comma-separated list of image names, returning you a TextureArray to pass to this method.  

  
   
## Properties
**AccumulatedFrame** As NSRect (read-only): Gives you the frame that contains the node’s plus all its subnode's frames rectangles.  
  
**Alpha** As Double: The transparency of the node with 0 = fully transparent and 1 = fully opaque.  
  
**Children** As iOSlibArray (read-only): An array of all the subnodes of this node.  
  
**ExecutesActions** As Boolean (read-only): True if the node is currently performing any actions.

**Frame** As NSRect (read-only): The frame of the node's content in the parent's coordinates without the subnodes' frames.
  
**Hidden** As Boolean: Think of this property as a combination of (not (Enabled and Visible)).  
  
**Name** As Text: Use this property to find instances or identities of nodes.  
  
**Parent** As iOSLiSKNode (read-only): You guessed right!  
  
**Paused** As Boolean: If True, no actions attached to the node and its children are processed during scene updates.   
  
**PhysicsBody** As iOSLibSKPhysicsBody: Here you can attach a Physicsbody object to the node that enables you to detect collisions and excert physical forces on it.  
  
**Position** As NSPoint: The position of the node in its parent coordinates.  
  
**Scene** As iOSLibSKScene (read-only): If the node is attached to a scene, you can find out about it here.  
  
**Speed** As Double: A speed modifier determining the speed of node actions with relation to its parent. A value of 2 makes the actions run twice as fast.  
  
**UserData** As iOSLibMutableDictionary: An optional dictionary you can use for custom data.  
  
**UserInteractionEnabled** As Boolean: If True, the node receives touch events. Default False.  
  
**XScale** As Double: A width modifier for the node and its descendants.  
  
**YScale** As Double: A height modifier for the node and its descendants.  
  
**ZPosition** As Double: Determines the layer height in relation to the node's parent. A positive value moves it closer to the viewer, a negative further to the background.  
  
**ZRotation** As Double: The counterclockwise rotation in radians around the node's center.  
  
##Methods
**ActionForKey** (Key As CFStringRef) As iOSLibSKAction: If an action by the name of key was sent to this node with a _RunActionWithKey_ method call, you can retrieve it here.  
  
**AddChild** (Child As IosLibSKNode): Adds a child node to the node.  
  
**ChildNode** (Name As CFStringRef) As iOSLibSKNode: If the node has a child with _Name_ attached to it, ou can find it here. Returns the last added node if more than one with _Name_ are registered.  
  
**ChildNodes** (Name As CFStringRef) As iOSLibArray Of iOSLibSKNode: The same as above, but returns an array.  
  
**ContainsPoint** (APoint As NSPoint) As Boolean: Returns True if a Point in the node coordinate's system lies inside its bounding box.  
  
**ConvertPointFromNode** (aPoint as NSPoint, aNode as iOSLibSKNode) As NSPoint: Converts a point from another node's coordinate system to that of the current node.  
  
**ConvertPointToNode** (aPoint as NSPoint, aNode as iOSLibSKNode) As NSPoint: Converts a point from the node's coordinate system to that of another node.  
  
**InParentHierarchy** (anotherNode as iOSLibSKNode) As Boolean: True if the node is in the children hierarchy of anotherNode.  
  
**InsertChild** (Child As iOSLibSKNode, Index As Integer): Inserts a Child in position Index of the node's child hierarchy.  
  
**IntersectsNode** (Node As iOSLibSKNode) As Boolean: Returns True if Node intersects the current node.  
  
**NodeAtPoint** (Point As NSPoint) As iOSLibSKNode: Returns the deepest descendant that intersects a Point.  
  
**NodesAtPoint** (Point As NSPoint) As iOSLibArray of iOSLibSKNode: Returns an array of all the nodes that intersect a Point.  
  
**RemoveActionForKey** (Key As CFStringRef): Removes the named action from the node if one exists.  
  
**RemoveAllActions**(): Removes all actions from the node.  
  
**RemoveAllChildren**(): Removes all the children the node carries.  
  
**RemoveChildrenInArray** (Array As iOSLibArray Of iOSLibSKNode): Removes all the children in the array from the node.  
  
**RemoveFromParent**(): Removes the node from its parent's child hierarchy.  
  
**RunAction** (Action As iOSLibSKAction): Runs an action on the node.  
  
**RunActionWithCompletionBlock** (Action As iOSLibSKAction, Block as iOSBlock): Runs an action on the node, calling Block after it finished.  
  
**RunActionWithEvent** (Action As iOSLibSKAction): Runs an action on the node, firing ActionFinished Event on completion.  
  
**RunActionWithKey** (Action As iOSLibSKAction, Key as CFStringREf): Runs an action on the node and saves it on it for further references under the name Key.  
  
**RunBlockOnChildren** (Childname as CFStringRef, Block As iOSBlock): Runs a Block on all children that match the name property. Block takes a Ptr to the current iosLibSKNode and a byref Boolean _stop_ that you can set to True to cancel further children processing. See _RunBlockOnChildrenTemplate_ method for the set-up.  
  
**SetScale** (Factor As Double): Resizes the node, a shortcut for _XScale_ and _YScale_.  
  
##Event
**ActionFinished**(): An event being fired after a _RunActionWithEvent_ method completed.
  