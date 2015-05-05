**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: complete**    

So this is what the whole framework is about! A SKSpriteNode is, as you will have guessed, the node subclass you use for displaying sprites. A sprite in this case can be a textured image, a colored square, or a textured image blended with a color.  

## Constructors
**Constructor** (aColor as iOSLibColor, aSize as NSSize): Creates a new colored sprite.  
  
**Constructor** (imageName As CFStringRef, _opt._ GenerateNormalMap As Boolean = False): Creates a new sprite from the name of an image you dropped or copied to your project. Will automatically use the correct resolution if you provide @2x and @3x versions. If GenerateNormalMap is True, will generate a normal map from the image texture without any filter attached to it. 
  
**Constructor** (Texture As iOSLibSKTexture, _opt._ aColor As iOSLibColor, _opt._ Size As NSSize): Creates a sprite from a SKTexture object.  If you define Size, it is resized to that size and if you define aColor, the color will be blended to the sprite texture according to the _ColorBlendFactor_ value.  
  
**Constructor** (Texture As iOSLibSKTexture, _opt._ Size As NSSize): Creates a sprite from a SKTexture object.  If you define Size, it is resized to that size.  

##Properties  
**Anchorpoint** as NSPoint: The point in the sprite's coordinate system (between 0;0 and 1;1) that defines "it's" point with respect to its position. Usually in the center (0.5; 0.5)  
  
**BlendColor** As iOSLibColor: A Color that is blended to the texture of your sprite.  
  
**BlendMode** As SKBlendMode: Lets you determine the way your node is drawn on screen. Refer to [Apple Documentaton: Blend modes](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/index.html#//apple_ref/c/econst/SKBlendModeAlpha) for the meaning of these values. Default is Alpha.  
  
**CenterRect** As NSRect: Defines what portions of your texture are used to fill the sprite. With the default value of (0; 0), (1; 1), the whole texture is scaled. If you define a Rect inside the bounds, the corners will not be stretched but the center inside this rect and the sections between the corners.    
  
**ColorBlendFactor** As Double: Determines how much of a _BlendColor_ is added to the texture. Takes values between 0 and 1.  
  
**LightingBitMask** As UInt32: Like the PhysicsBody bitmasks, this value is used by lighting objects to see if the sprite reacts on its light by checking this value against the light's bitmask setting.  
  
**NormalTexture** As iOSLibSKTexture: With a NormalTexture, you can add perspective to your sprite by 3D lighting. Please refer to [Apple Dev Docs](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKTexture_Ref/index.html#//apple_ref/doc/uid/TP40013027-CH1-SW28) on how to create one.  
  
**Shader** As iOSLibSKShader: Here you can attach a custom shader to your Sprite.  
  
**ShadowCastBitMask** As UInt32: Another BitMask determining if the sprite casts a shadow.  
  
**ShadowedBitMask** As UInt32: Another BitMask determining if a light can cast a shadow on the sprite.

**Size** As NSSize: The size of the node.  
  
**Texture** As iOSLibSKTexture: The texture that is used to draw the sprite (if it's not a simple colored sprite).