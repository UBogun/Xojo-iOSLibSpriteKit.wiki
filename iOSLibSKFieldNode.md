**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: complete**    

A SKFieldNode is used to apply physics effects on SKPhysicsBodies within a specific part of the screen. Beyond several real physics simulations it is also possible to create custom fields.  
**SKFieldNodes are not available on iOS 7!**  
_Please refer to [Apple Dev Docs](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKFieldNode_Ref/#//apple_ref/occ/clm/SKFieldNode/vortexField) for further information on the meaning of each property for a certain FieldNode.  
  
## Constructors
_Again, there is no single constructor available for this SpriteKit class to avoid creating too many subclasses. Use one of the shared method constructors instead:_
  
**CustomField** (Block As iOSBlock): Creates a new Fieldnode with a customized force. The block method should take Position as Vector_Float3, Velocity as Vector_Float3, Mass as Single, Charge as Single, Time as Double and return a single value for the force calculated for these parameters. I have included a _SKFieldForceEvaluatorBlockTemplate_ for easier implementation.  
  
**DragField**(): Creates a FieldNode that applies a force resisting the motion of PhysicsBodies.  
  
**ElectricField**(): Creates a FieldNode that applies an electrical force on PhysicsBodies. This field models the first parent of the Lorentz equation.  
  
**LinearGravityField** (Vector As Vector_Float3): Creates a FieldNode that accelerates PhysicsBodies in a specific direction. For Earth Vector would be (0; -9.8) (Z is mostly ignored in SpriteKit methods using Vector_Float3 parameters.)  
  
**MagneticField**(): Creates a FieldNode that applies an magnetic force on PhysicsBodies. This field models the second parent of the Lorentz equation.  
  
**NoiseField** (Smoothness as Double, AnimationSpeed as Double): Creates a FieldNode that applies randomized acceleration to the motion of PhysicsBodies. Snowstorms can be simulated by NoiseFields.  _Smoothness_ is a value between 0.0 and 1.0 where 1.0 represents uniform acceleration. _Speed_ is the speed rate at which the noise field should change, with 0.0 meaning no change at all.  
  
**RadialGravityField**(): Creates a FieldNode that accelerates PhysicsBodies towards it. Use this FieldNode to simulate gravity (or repulsion) between PhysicsBodies.  
  
**SpringField**(): Creates a FieldNode that applies a spring-like force on PhysicsBodies. A positive _Strength_ value means the node is pulling PhysicsBodies towards itself.  
  
**TurbulenceField** (Smoothness as Double, AnimationSpeed as Double): Creates a FieldNode that applies randomized acceleration to the motion of PhysicsBodies, very much like the _NoiseField_. In the case the acceleration's magnitude is proportional to a body’s velocity.   
   
**VelocityField** (Vector as Vector_Float3): Creates a FieldNode that gives PhysicsBodies a constant velocity.  
  
**VelocityField** (Texture as iOSLibSKTexture): Creates a FieldNode that gives PhysicsBodies a velocity. Its value is determined by a texture lookup based on the PhysicsBody's location relative to the node.  
  
**VortexField**(): Creates a FieldNode that applies a perpendicular force on PhysicsBodies. 
 
##Properties  
**AnimationSpeed** As Single: The rate at which a NoiseField or TurbulenceField changes its values.  
  
**CategoryBitMask** As UInt32: Only Sprites matching on of the bits of this Bitmask in their _FieldBitMask_ property are influenced by the FieldNode.    
  
**Direction** As VectorFloat3: The direction of a velocity Field node in m/s^2.  
  
**Enabled** As Boolean: Whether the field is active.  
  
**Exclusive** As Boolean: If True, the FieldNode overrides all other FieldNodes that might otherwise influence its effects.  
  
**Falloff** As Single: The rate of decay of the FieldNode's strength as the distance between it and the influenced node increases.    
  
**MinimumRadius** As Single: Minimum value for distance-based effects. Any distance shorter than this value is treated as being equal to it.  
  
**Region** As iOSLibSKRegion: The area relative to the node's origin that the field effects.  
    
**Smoothness** As Single: Smoothness of the noise used to generate the forces. 1.0 means total uniformity.  
  
**Strength** As Single: The strength of the field's force.  
  
**Texture** As iOSLibSKTexture: A normal texture that specifies the velocities in a VelocityFieldNode.
  
## Shared Properties
**ClassAvailable** As Boolean (read-only): Use this value to determine if your app runs on iOS 8 minimum.
  
