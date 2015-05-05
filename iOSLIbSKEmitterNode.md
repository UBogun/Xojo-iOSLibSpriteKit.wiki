**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: fairly complete**, sequence properties not yet implemented. Have to understand SKKeyframeSequence first …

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
  
**ParticleBlendMode** As SKBlendMode: Gives you options on how the particles are blended into the screen.  
  
**ParticleColor** As iOSLibColor: If ParticleColorBlendFactor > 0.0, this color is blended accordingly to this factor (between 0.0 and 1.0) to he texture.  
  
**ParticleColorAlphaRange** As Double: Variation Range for _ParticleColor_'s alpha value.  
  
**ParticleColorAlphaSpeed** As Double: Change over time for this value.  
  
**ParticleColorBlendFactor** As Double: See _ParticleColor_.  
  
**ParticleColorBlendFactorRange** As Double: Variation Range.  
  
**ParticleColorBlendFactorSpeed** As Double: Change over time.  
  
**ParticleColorRedRange/BlueRange/GreenRange** As Double: Variation ranges to _ParticleColor_’s respective color properties.  
  
**ParticleColorRedSpeed/BlueSpeed/GreenSpeed** As Double: Property changes over time to _ParticleColor_’s respective color properties.  
  
**ParticleLifetime** As Double: Lifetime of a particle in seconds.  
  
**ParticleLifetimeRange** As Double: Random variation range to it.  
  
**ParticlePosition** As NSPoint: Starting points for the particles. This property can be also made dynamic by defining a _TargetNode._  
  
**ParticlePositionRange** As CGVector: Random variation to the Position with the vector carrying the x and y variation.  
_Example:_ Say you want to create a background of falling snowflakes. After assigning texture and other properties, set the _ParticlePosition_ like  
`myEmitterNode.ParticlePosition = NSPoint (mySKViewer.Width/2, mySKviewer.height)`
This way the Emitternode starts creation in the middle of the top row of the view. Add  
`myEmitterNode.ParticlePositionRange = CGVector (myskViewer.Width, 0)`
which makes the creation point take a random x position across the whole width of the view but keeps its y position constantly on top.  
  
**ParticleRotation** As Double: Initial rotation factor in radians.  
  
**ParticleRotationRange** As Double: Rotation variation range.  
  
**ParticleRotationSpeed** As Double: Rotation variation change over time.  

**ParticleScale** As Double: Initial scale factor. 
  
**ParticleScaleRange** As Double: Variation Range.  
  
**ParticleScaleSpeed** As Double: Change over time.  
  
**ParticleSize** As NSSize: Initial scale factor. Default is a zero size (or the size of the _ParticleTexture_ property). If you want to to create simple rectangular colored sprites, change this value.  
  
**ParticleSpeed** As Double: Initial speed of new particles in points per second.  
  
**ParticleSpeedRange** As Double: Random variation range.  
  
**ParticleToEmit** As UInteger: If you want to create a certain number of Particles, change this value. Its default of 0.0 means particles are created endlessly.  
  
**ParticleZPosition** As Double: Average starting screen depth of a particle.  
  
**ParticleZPositionRange** As Double: Random variation range.  
  
**ParticleZPositionSpeed** As Double: Change over time.  
  
**Shader** As iOSLibSKShader: A custom shader you can attach to the particles.  
  
**TargetNode** As iOSLibSKNode: When you define a targetnode, the Emitternode redirects its _ParticlePosition_ to the position of this node.  
  
**XAcceleration** As Double: An acceleration value that is useful for simulating wind, gravity and other effects.  
  
**YAcceleration** As Double: An acceleration value that is useful for simulating wind, gravity and other effects.  

## Methods
**AdvanceSimulationTime** (Seconds As Double): Advances the simulation time. If you have an Emitternode that creates a background or rain, snow, … effect, it would usually need time to feel the screen if it emits from one position. With his method you can advance the simulation to start with a filled screen.  
  
**ResetSimulation**(): Resets the emitter and its particles.  


 



  


  
