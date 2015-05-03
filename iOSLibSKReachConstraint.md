**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKReachConstraint, the iOS native class for inverse kinematics constraints attached to a SKSpriteNode.  
You use SKReachConstraints together with at limits for lower and upper angle values.   
To be used, a constraint must be added to an iOSLib(Mutable)Array that contains all the ReachConstraints added to a node.
  
**IMPORTANT** _iOSLibSKReachConstraints are not available for iOS 7. In case you develop for iOS 7 too, check the `ClassAvailable` shared property first._ 

## Constructor
**Constructor** (LowerAngleLimit As Double, UpperAngleLimit As Double): Returns a ReachConstraint that limits the angle of an inverse kinematics motion to the specified values. Both values in radians. _Use `DegreestoRadians` module method if you prefer to enter degrees.
  
## Properties
**LowerAngleLimit** As Boolean: The lower angle limit in radians.  
  
**UpperAngleLimit** As Boolean: The upper angle limit in radians.  
  
##Shared Property  
**ClassAvailable** As Boolean (read-only): SKReachConstraints did not exist before iOS 8. Check this property if you build for iOS 7 too before relying on constraints.
