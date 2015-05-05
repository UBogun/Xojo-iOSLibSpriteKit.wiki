**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: fairly complete**

A SKEmitternode behaves very much like an iOSCAEmitter layer, which means it lets you create a multitude of visual animated objects in a SKView/SKViewer. While the emitted particles are basically SpriteNodes, they do not carry a SKPhysicsBody (thus won't be able to register contacts and collisions) and, while they can carry a SKAction object, are usually animated without one and a much more lightweight in terms of processing power consumption.  
**Please note that a new Emitternode starts with a _ParticleBirthRate_ of 0.0 so you won't see anything until you change this value.**  

## Constructors
**Constructor** (): Creates a new, empty iosLibSKEmitterNode.
  
##Properties  
_Most of the Particle properties come in two or three different tastes: The value itself as a double, a Double Range property which optiionally adds a random variation the the value (with a value between ± 0.5 * Range added) and in some cases a Speed property which gives a increase/decrease factor to the value over time. Please refer to [Apple Dev Docs](https://developer.apple.com/library/mac/documentation/SpriteKit/Reference/SKEmitterNode_Ref/) for a more in-depth discussion and `ParticleAlpha` where the differences are explained more verbose._  
  
**EmissionAngle** As Double: The angle the node emits its particle in radians.  
  
**EmissionAngleRange** As Double: Random variation range for the property above.  
  
**FieldBitMask** As UInt32: If a iOSLibSKFieldNode's _CategoryBitMask_ property matches the value of this property for at least one bit set, the field's effects are applied to the particles.  
  
**ParticleAction** As iOSLibSKAction: You can attach a SKAction to the particles but should check the performance on real devices!  
  
**ParticleAlpha** As Double: The alpha value of emitted particles.  
  
**ParticleAlphaRange** As Double: A random variation range to the property above.  
  
**ParticleAlphaSpeed** As Double: A modifier over time for _ParticleAlpha_ in value change/second.  
  
**ParticleBirthRate** As Double: Determines the emitted particles/second. Default 0.0.  
  


