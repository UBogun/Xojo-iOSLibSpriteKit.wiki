**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: fairly complete**

A SKEmitternode behaves very much like an iOSCAEmitter layer, which means it lets you create a multitude of visual animated objects in a SKView/SKViewer. While the emitted particles are basically SpriteNodes, they do not carry a SKPhysicsBody (thus won't be able to register contacts and collisions) and, while they can carry a SKAction object, are usually animated without one and a much more lightweight in terms of processing power consumption.  

## Constructors
**Constructor** (): Creates a new, empty iosLibSKEmitterNode.
  
##Properties  
