Welcome to the Xojo-iOSLib SpriteKit wiki!

iOSLibSpriteKit is an extension for iOSLib, the Xojo declare library for extended iOS features and classes. 
You have to install iOSLib too if you want to use iOSLibSpriteKit but you can use iOSLib without the SpriteKit extension. To use, just copy both project folders into your project.  
EDIT: _This seemed to render SpriteKitView useless, so iOSLib is currently included to avoid such problems._  

## IMPORTANT !!
**This documentation was not yet fully updated to the new naming scheme of iOSLib Unified. If you encounter any classes or objects starting with "iOSLib", please replace this name part with "Apple". So for example "iOSLibSKView" is "AppleSKView" now.**  
  
  
# Contents  
##[General overview and use](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/General-overview-and-use)  
Click on the headline. Here you find some basic information if you're new to SpriteKit.    
  
## Classes  
* [AppleSKAction](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKAction): Implementation of SKAction, action objects you attach to nodes that perform actions on them.  
* [AppleSKConstraint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKConstraint): SKConstraints can be attached to a SKNode and behave very much like constraints used from iOS controls. They are processed during a SKScene update phase.
* [AppleSKCropNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKCropNode): Implementation of SKCropNode, a SKNode subclass to mask node's content.
* [AppleSKSCene](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKSCene): A AppleSKNode subclass that is the base node attached to a iOSLibSKView in order to show content.  
* [AppleSKEffectNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/AppleSKEffectNode): A node that allows you to attach a CIFilter object to its visual representation.  
* [AppleSKEmitterNode](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLIbSKEmitterNode): A SKNode subclass used to emit low-impact, high-frequency and -number particles.  
* [AppleSKFieldNode](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKFieldNode): A SKNode subclass to simulate physics fields in parts of the screen.  
* [AppleSKLabelNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKLabelNode): Implementation of SKLabelNode, a SKNode subclass that displays text content. 
* [AppleSKMutableTexture](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKMutableTexture): A SKTexture subclass that allows you to change a texture content during runtime.  
* [AppleSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode): The base class of visible objects in a SKView.   
* [AppleSKPhysicsBody](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKPhysicsBody): Implementation of SKPhysicsBody that you need for collision testing and physics simulations.  
* [AppleSKPhysicsContact](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKPhysicsContact): Implementation of SKPhysicsContact, more or less a data structure defining values of a contact between two SKPhysicsBodies.  
* [AppleSKPhysicsJoint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJoint): Base class for connecting two PhysicsBodies.  
* [AppleSKPhysicsJointFixed](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJointFixed): PhysicsJoint subclass for connecting two PhysicsBodies with a fixed joint. 
* [AppleSKPhysicsJointLimit](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJointLimit): PhysicsJoint subclass for connecting two bodies with a rope-like connection.  
* [AppleSKPhysicsJointPin](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJointPin): PhysicsJoint subclass for connecting two PhysicsBodies with a pin-like connection, allowing them to rotate around the pin.  
* [AppleSKPhysicsJointSliding](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJointSliding): PhysicsJoint subclass that allows you to connect two bodies with a sliding joint, a connection point that can slide along an axis.  
* [AppleSKPhysicsJointSpring](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKPhysicsJointSpring): PhysicsJoint subclass for connecting two PhysicsBodies with a spring.
* [AppleSKPhysicsWorld](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKPhysicsWorld): Implementation of SKPhysicsWorld that defines basic properties for physics simulation.  
* [AppleSKRange](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKRange): A helper class for iOSLibSKConstraints.  
* [AppleSKReachConstraint](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKReachConstraint): A constraint class for inverse kinematics motions.  
* [AppleSKRegion](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKRegion): A SpriteKit class for defining regions, especially for SKFieldNodes.
* [AppleSKShader](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKShader): A SpriteKit class for defining custom OpenGL Es shaders.  
* [AppleSKShapeNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKShapeNode): A node subclass used to draw geometrical shapes and paths.  
* [AppleSKSpriteNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKSpriteNode): A SKNode subclass which is used to draw textures and colored frames on screen.  
* [AppleSKTexture](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKTexture): Implementation of SKTexture, a class used to prepare image files for faster handling.  
* [AppleSKTextureAtlas](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKTextureAtlas): A class for handling collections of SKTextures beloinging to the same class of sprite.  
* [AppleSKTouch](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKTouch): An iOSLibTouch subclass which converts a touch location to a node's coordinate system.  
* [AppleSKTransition](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKTransition): Transitions between two scenes you can use with the _PresentScene_ method of a SKView/SKViewer.  
* [AppleSKUniform](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKUniform): A data wrapper class used by SKShaders.  
* [AppleSKView](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKView): An implementation of SKView, the class to view SpriteKit content in.  
* [AppleSKVideoNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKVideoNode): Another node subclass for displaying AV content.
  
## Controls  
* [AppleSKViewer](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKViewer): A Xojo iOSUserControl that creates a AppleSKView and a communication interface with the AppleSKSceneWithInterface subclass you attach to it and that offers conversion and convenience methods so you can use Xojo data types throughout your project.  
      
## Disclaimer
This software is delivered AS IS. You are free to use it in your project, modify it according to your needs and you are very welcome to share your contributions too.
I can not guarantee for data loss, computer problems and all that stuff that may arise from using the classes and methods, but I do guarantee that I use them myself
in my projects and have not experienced such. Therefore the usual legal warning: Use at your own risk!
  
## Copyright & License
Written 2015 by Ulrich Bogun, xojoblog.me. This is a private project not connected to my job as german Xojo evangelist.
This all is only possible because of the tremendous help of some extraordinary gurus sharing their wisdom on forum.xojo.com and, of course, the guys behind MacOSLib – without looking into it iOS declares would still be foreign to me.
Therefore a copyright would be very stange and wrong. Again: iOSLib is free to use.

However, you surely can imagine this took me (and will probably take) a lot of time, and I want to continue refining the classes and adding more to them.
If you use the classes and find them useful, feel absolutely free to send me a "keep it up"-contribution via PayPal to bogun (insert at sign) satzservice.de.
The amount is completely up to you and every sum will be appreciated regardless of its height.
If you cannot afford a few bucks or don't want to: Hey, that's still ok!
Maybe you like to send me a line abot their use or add a "Uses iOSLib …" line to your splashscreen.
And if not you’re still not a bad guy. Enjoy, share, contribute.
##License fee
In the case of iOSLibSpriteKit, anyway, I have a minimum fee: If you use iOSLibSpriteKit in your game and it makes it to the App store, please send me one license of it.