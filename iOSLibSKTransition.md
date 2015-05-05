**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKTransition, the iOS native class for nicely animated transitions between SKScenes. You use it in conjunction with a iOSLibSKView's or iOSLibSKViewer's _PresentScene_ method which takes an optional Transition as second parameter.  

## Constructors
_There is no single constructor for this class. Too many similar parameters would have meant to create a lot of subclasses. Instead, there is only one iOSLibSKTransition class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myTransition As iOSLibSKTransition = iOSLibSKTransition.Crossfade (FadeTime)` or easier  for a SKView or SKViewer:  
`myView.presentscene (NewScene As iOSLibSKScene(WithInterface), iOSLibSKTransition.Crossfade (FadeTime))`  
  
_All Durations are Doubles to be read as time in seconds._  
  
**Crossfade** (Duration As Double): Creates a crossfade between two scenes.  

**DoorsCloseHorizontal** (Duration As Double): The new scene appears as a pair of closing doors.  
  
**DoorsCloseVertical** (Duration As Double): The new scene appears as a pair of vertically closing doors.  
  
**DoorsOpenHorizontal** (Duration As Double): The new scene appears behind a pair of opening doors.  
  
**DoorsOpenVertical** (Duration As Double): The new scene appears behind a pair of vertically opening doors.  

**Doorway** (Duration As Double): The new scene appears behind a pair of opening doors and gets zoomed in.  
  
**Fade** (Duration As Double): Fades to black and then fades the new scene in.  
  
**FadeWithColor** (aColor as iOSLibColor, Duration As Double): Fades to aColor and then fades the new scene in.  
  
**FlipHorizontal** (Duration As Double): Both scenes are flipped around a horizontal line through the center of the view.  
  
**FlipVertical** (Duration As Double): Both scenes are flipped around a vertical line through the center of the view.  

**MoveIn** (Direction as SKTransitionDirection, Duration As Double): Moves the new scene in on top of the old scene.  
  
**Push** (Direction as SKTransitionDirection, Duration As Double): The new scene moves in and pushes the old scene away.  
  
**Reveal** (Direction as SKTransitionDirection, Duration As Double): The old scene moves out of the view and reveals the new one underneath.   
  
**Transition** (Filter as iOSLibCIFilter, Duration As Double): A transition with a Core Image filter.  
  
## Properties  
**PausesIncomingScene** As Boolean: Determines if the new scene is stopped during the transition. Default True.  
  
**PausesOutgoingScene** As Boolean: Determines if the old scene is stopped during the transition. Default True.  