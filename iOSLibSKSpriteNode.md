**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: fairly complete**, Shader missing because there is no SKShader class yet.    

So this is what the whole framework is about! A SKSpriteNode is, as you will have guessed, the node subclass you use for displaying sprites. A sprite in this case can be a textured image, a colored square, or a textured image blended with a color.  

## Constructors
**Constructor** (aColor as iOSLibColor, aSize as NSSize): Creates a new colored sprite.  
  
**Constructor** (imageName As CFStringRef, _opt._ GenerateNormalMap As Boolean = False): Creates a new sprite from the name of an image you dropped or copied to your project. Will automatically use the correct resolution if you provide @2x and @3x versions. If GenerateNormalMap is True, will generate a normal map from the image texture without any filter attached to it. 
  
**Constructor** (Texture As iOSLibSKTexture, _opt._ aColor As iOSLibColor, _opt._ Size As NSSize): Creates a sprite from a SKTexture object.  If you define Size, it is resized to that size and if you define aColor, the color will be blended to the sprite texture according to the _ColorBlendFactor_ value.  
  
**Constructor** (Texture As iOSLibSKTexture, _opt._ Size As NSSize): Creates a sprite from a SKTexture object.  If you define Size, it is resized to that size.  
  
  

  

##Properties  
**BlendMode** As SKBlendMode: Lets you determine the way your node is drawn on screen. Refer to [Apple Documentaton: Blend modes](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/index.html#//apple_ref/c/econst/SKBlendModeAlpha) for the meaning of these values. Default is Alpha.  
  
