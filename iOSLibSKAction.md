**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKAction, the iOS native class for actions attached to s SKSpriteNode.  
As the name suggests, this is where the action goes, on the GPU, and highly customizable.
In general, you do not have to use SKAction objects and can program your sprite animations during one of the several Scene events by hand. SKactions, on the other hand, can free you from timer handling and can be very comfortable, because you can save them on a node and call them later again by their name.

## Constructors
_There is no single constructur for this class. Too many similar parameters would have meant to create a lot of subclasses, and we already have that many Node subclasses!. Instead, there is only one iOSLibSKAction class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myAction As iOSLibSKAction = iOSLibSKAction.FadeIn (FadeInTime)`   
  
**AnimateWithTextures** (Textures As iOSLibArray of iOSLibSKTexture, TimePerFrame As Double, _opt._ Resize As Boolean, _opt._ Restore As Boolean): This animation loops the texture of the node once through the array, pausing TimePerFrame seconds between each. Reversible.  
If _Resize_ Is True, the node is resized to match each texture's size. If no, the sprite size remains constant.  
If _Restore_ is True, the sprite is returned to the texture it carried before the animation started.  
_Please note that `iOSLibMutableArray` carries a `TextureArray` shared method which you can pass a comma-separated list of image names, returning you a TextureArray to pass to this method._  

**Colorize** (aColor as ioslibcolor, Blendfactor as Double, Duration As Double): Animates the _BlendColor_ property of a node together with the BlendFactor to the new values over _Duration_ seconds. Non-Reversible.  
  
**Colorize** (Blendfactor as Double, Duration As Double): Same as above, but uses the node's _BelendColor_ property. Non-Reversible.  
  
**FadeAlphaBy** (Factor As Double, Duration As Double): Creates an _Alpha_ relative animation over _Duration_ seconds. Reversible.  
  
**FadeAlphaTo** (Alpha As Double, Duration As Double): Creates an _Alpha_ animation to the new value over _Duration_ seconds. Non-Reversible.  
  
**FadeIn** (Duration As Double): Need I say more?  
  
**FadeOut** (Duration As Double): And I think you guess this right too.  
  
**FalloffBy** (Factor As Single, Duration As Double): Creates a relative change in a PhysicsField _falloff_ value. Reversible.   
   
**FalloffTo** (Falloff As Single, Duration As Double): Creates a change in a PhysicsField _falloff_ value to the new value. Non-Reversible.   
   
**FollowPathOrientedWithDuration** (aPath as iOSLibCGPath, asOffset as Boolean, orientToPath as Boolean, Duration As Double): Makes the node follow a certain Path.   
If _asOffset_ is True, does not take the path as absolute values but starts it from the current position of the node.  
If _OrientToPath_ Is True, changes the node's _ZRotation_ value so it faces the center of the path. Reversible.   
  
**FollowPathOrientedWithSpeed** (aPath as iOSLibCGPath, asOffset as Boolean, orientToPath as Boolean, Speed As Double): Almost the same as above, but takes the speed in points per second instead of the duration.  
  
**FollowPathWithDuration** (aPath as iOSLibCGPath, Duration As Double): Makes the node follow a certain Path.   

**FollowPathWithSpeed** (aPath as iOSLibCGPath, Speed As Double): Makes the node follow a certain Path.   
  
**Group** (ActionGroup As iOSLibArray Of iOSLibSKAction): Takes an array of actions and makes them perform simultaneously.  
_Please note `iOSLibMutableArray`carries an `ObjectArray`shared method which you can pass a comma-separated list of iOSLibGeneralObjects, so a method call could look like_  
`Dim myGroup As iOSLibSKAction = iOSLibSKAction.Group (iOSLibMutableArray.ObjectArray(iosLibSKAction.FadeIn (10), iosLibSKAction.PlaySound ("Appearance.mp3"), iosLibSKAction.MoveToX (150)))`  
see also _Sequence_.  
  
**Hide**(): Sets the _Hidden_ property of the node to True. See _Unhide_. Reversible. _Has no duration!_     
  
**MoveBy** (x as Double, y as Double, Duration As Double): Moves the node relative to its current position. Reversible.  
  
**MoveBy** (Delta As CGVector, Duration As Double): Moves the node relative to its current position but takes a CGVector structure. Reversible.  
  
**MoveTo** (aPoint As NSPoint, Duration As Double): Moves the node to a new position. Non-Reversible.  
  
**MoveToX** (X As Double, Duration As Double): Moves the node to a new x position. Non-Reversible.  
  
**MoveToY** (Y As Double, Duration As Double): Moves the node to a new x position. Non-Reversible.  
  
**PerformSelector** (SEL As Ptr, Target As iOSLibSKNode): With this method you can create an action that calls a native iOS method on the selected node. You can get the _SEL_ to a method by calling the _NSSelectorFromString_ (SelectorName As CFStringRef) global method of the _ObjectiveCRuntime_ module.  
_Please note this method takes a target, so it does not perform necessarily on the node you attach this action to._  
  
**PlaySound** (SoundName As CFStringRef, _opt._ WaitForCompletion As Boolean = False): Plays a sound from a soundfile you copied or dragged into your project. _Needs the soundfilename with extension!_ Non-Reversible of course.    
If _WaitForCompletion_ is true, the action completes after playing the sound. This is important if you call it with a Block, an event or as part of a Sequence.    
  
**ReachToNodeWithDuration** (TargetNode as ioslibsknode, RootNode As iosLibskNode, Duration As Double): Creates an action that rotates a series of nodes connected with iOSLibSKPhysicsJoints between the node the action is cast upon and _RootNode_ so that the current node is closer to  _TargetNode_. Non-Reversible. Not for iOS 7.  
  
**ReachToNodeWithVelocity** (TargetNode as ioslibsknode, RootNode As iosLibskNode, Velocity As Double): The same as above, only this time using a maximum speed at which the node should travel. Non-Reversible. Not for iOS 7.
 
**ReachToPoint** (aPoint as NSPoint, RootNode As iosLibskNode, Velocity As Double): The same as above, but this time addressing a Point in screen corrdintaes instead of a TargetNode. Non-Reversible. Not for iOS 7.  

**RemoveFromParent**(): Immediately removes the node from its parent. Non-Reversible. 
  
**RepeatAction** (action as ioslibskaction, _opt._ count as uinteger = 0): Repeats an action _Count_ times. If _Count_ is 0, repeats it forever.  
  
**ResizeBy** (Width as Double, Height as Double, Duration As Double): Resizes the node by the relative values provided. Reversible.  
  
**ResizeTo** (Width as Double, Height as Double, Duration As Double): Resizes the node to the absolute values provided. Non-Reversible.  
  
**ResizeToHeight** (Height as Double, Duration As Double): Resizes the node height to the absolute value provided. Non-Reversible.  
  
**ResizeToWidth** (Width as Double, Duration As Double): Resizes the node width to the absolute value provided. Non-Reversible.  
  
**RotateByAngle** (Angle as Double, Duration As Double): Rotates the node by a relative angle in radians. Reversible.  
_If you prefer to enter degrees, simply use the _Double.DegreetoRadians_ extension method._   
  
**RotateToAngle** (Angle as Double, Duration As Double, _opt._ ShortestUnitArc As Boolean = False): Rotates the node to an absolut angle in radians. Non-Reversible.  
If _ShortestUnitArc_ is True, the rotation is performed in the shortest angle to its end value.  

**RunActionOnChild** (Action as iOSLibSKAction, Childname as CFStringRef): Lets you run a provided action on a child of the node which you call by its name.  
  
**RunBlock** (Block As iOSBlock, _opt._ Duration As Double): This lets you fully customize your actions. Simply create a method somewhere in your project and create a Block with `Dim myBlock As New iOSBlock (AddressOf customMethodName)` and then pass it to his method.  
If you define _Duration_, the block is repeated as long as the action performs.  
  
**ScaleBy** (Scale As Double, Duration As Double): Modfies the _Scale_ property of the node by the relative value provided. Reversible.  
  
**ScaleTo** (Scale As Double, Duration As Double): Sets the _Scale_ property of the node to the absolute value provided. Non-Reversible.  
   
**ScaleXBy** (XScale As Double, Duration As Double): Modfies the _XScale_ property of the node by the relative value provided. Reversible.  
   
**ScaleXTo** (XScale As Double, Duration As Double): Sets the _XScale_ property of the node to the absolute value provided. Non-Reversible.  
  
**ScaleXYBy** (XScale As Double, YScale As Double, Duration As Double): Modfies the _XScale_ and the _YScale_ property of the node by the relative values provided. Reversible.  
   
**ScaleXYTo** (XScale As Double, YScale As Double, Duration As Double): Sets the _XScale_ and the _YScale_ property of the node to the absolute values provided. Non-Reversible.  

**ScaleYBy** (YScale As Double, Duration As Double): Modfies the _YScale_ property of the node by the relative value provided. Reversible.  
   
**ScaleYTo** (XScale As Double, Duration As Double): Sets the _YScale_ property of the node to the absolute value provided. Non-Reversible.  
  
**Sequence** (ActionArray As iOSLibArray of iOSLibSKAction): Creates an action with the supplied actions running consecutively.  
  
**Sequence** (ActionArray() As ParamArray of iOSLibSKAction): The same but you can pass a comma-separated list of SKActions.  
  
**SetTexture** (Texture as iOSLibSKTexture, _opt._ Resize as boolean = false): Immediately changes the texture of a SpriteNode to the new. Resizes the node to the Texture's size if _Resize_ is True. Non-Reversible.  
  
**SpeedBy** (Speed As Double, Duration As Double): Modifies the node's animation speed by the new value. Reversible.  
  
**SpeedTo** (Speed As Double, Duration As Double): Sets the node's animation speed to the new value. Non-Reversible.  
  
**StrengthBy** (strength as single, duration as Double): Modifies the Physic's field _Strength_ by the value. Reversible.  
  
**StrengthTo** (strength as single, duration as Double): Sets the Physic's field _Strength_ to the value. Non-Reversible.  
  
**Unhide**(): Sets the _Hidden_ property of the node to False. See _Hide_. Reversible. _Has no duration!_  
  
**Wait** (Duration As Double, _opt._ DurationRange As Double): Waits for the determined time in seconds. Variies this value by a random value ± half of _DurationRange_.  
  
## Properties  
**Duration** As Double: The duration of the action in seconds.  
  
**ReversedAction** As iOSLibSKAction (read-only): Returns you the reversed action as a new action. _Please note that not all actions are reversible! In that case, a copy of the action is returned._  
  
**Speed** As Double: A speed factor that determines how fast the animation runs. Default is 1.0. 2.0  = twice as fast.  
  
**TimingFunction** As iOSBlock (write-only): Instead of using a pre-defined _TimingMode_, you can define a custom block that takes a Double As passed action time (between 0.0 and 1.0) and returns a Double as result for this time.  
  
**TimingMode** As iOSLibSKActionTimingMode: Lets you chose between Linear, EaseIn, EaseOut and EaseInEasOut modes.  
  
