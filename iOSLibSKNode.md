**Inherits from [iOSLibResponder](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibResponder)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKNode, the iOS native class for SpriteKit content.  
In a SpriteKit app, basically everything shown in a SKView is a node, beginning with the scene itself. Although SKNode carries a lot of properties and methods itself, you will mostly not instantiate one on its own but use one of the many subclasses.  
You will most likely want to address a SKNode by its name property. Please refer to [Apple](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/) for a description of the node tree search language syntax(!)

## Constructors
**Constructor** (): Creates a new, empty iOSLibSKNode.  
  
**Constructor** (SKSFileName As CFStringRef): This loads a new node by loading an .SKS archive file you created with XCode that you dragged or copied into your project. Don't forget to add the image files to your project too! You can find a project to try [at this raywenderlich.com tutorial.](http://www.raywenderlich.com/80917/sprite-kit-inverse-kinematics-swift) (look for "download starter project")
  
## Properties
**AccumulatedFrame** As NSRect (read-only): Gives you the frame that contains the node’s plus all its subnode's frames rectangles.  
  
**Alpha** As Double: The transparency of the node with 0 = fully transparent and 1 = fully opaque.  
  
**Children** As iOSlibArray (read-only): An array of all the subnodes of this node.  
  
**Constraints** As iOSLibArray: An array of iOSLibSKConstraints attached to this node. See _AddConstraint_ and _RemoveConstraint_ methods. _Not available in iOS 7!_ 

**ExecutesActions** As Boolean (read-only): True if the node is currently performing any actions.

**Frame** As NSRect (read-only): The frame of the node's content in the parent's coordinates without the subnodes' frames.
  
**Hidden** As Boolean: Think of this property as a combination of (not (Enabled and Visible)).  
  
**Name** As Text: Use this property to find instances or identities of nodes.  
  
**Parent** As iOSLiSKNode (read-only): You guessed right!  
  
**Paused** As Boolean: If True, no actions attached to the node and its children are processed during scene updates.   
  
**PhysicsBody** As iOSLibSKPhysicsBody: Here you can attach a Physicsbody object to the node that enables you to detect collisions and excert physical forces on it.  
  
**Position** As NSPoint: The position of the node in its parent coordinates.  
  
**ReachConstraints** As iOSLibArray: An array of iOSLibSKReachConstraints attached to this node. See _AddReachConstraint_ and _RemoveReachConstraint_ methods. _Not available in iOS 7!_  
  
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
  
**AddConstraint** (Constraint As iOSLibSKConstraint): Adds a SKConstraint to the _Constraints_ property.  
  
**AddReachConstraint** (Constraint As iOSLibSKReachConstraint): Adds a SKReachConstraint to the _ReachConstraints_ property.  
  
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
  
**RemoveConstraint** (Index As UInteger): Removes the constraint at index from the _Constraints_ property.  
  
**RemoveReachConstraint** (Index As UInteger): Removes the reachconstraint at index from the _ReachConstraints_ property.  
  
**RemoveFromParent**(): Removes the node from its parent's child hierarchy.  
  
**RunAction** (Action As iOSLibSKAction): Runs an action on the node.  
  
**RunActionWithCompletionBlock** (Action As iOSLibSKAction, Block as iOSBlock): Runs an action on the node, calling Block after it finished.  
  
**RunActionWithEvent** (Action As iOSLibSKAction): Runs an action on the node, firing ActionFinished Event on completion.  
  
**RunActionWithKey** (Action As iOSLibSKAction, Key as CFStringREf): Runs an action on the node and saves it on it for further references under the name Key.  
  
**RunBlockOnChildren** (Childname as CFStringRef, Block As iOSBlock): Runs a Block on all children that match the name property. Block takes a Ptr to the current iosLibSKNode and a byref Boolean _stop_ that you can set to True to cancel further children processing. See _RunBlockOnChildrenTemplate_ method for the set-up.  
  
**SetScale** (Factor As Double): Resizes the node, a shortcut for _XScale_ and _YScale_.  
  
##Event
**ActionFinished**(): An event being fired after a _RunActionWithEvent_ method completed.
  