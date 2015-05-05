**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: fairly complete**, Shader missing because there is no SKShader class yet.    

If you need special effects on a node, SKEffectNode is what you are looking for. An effectnode renders the node and its children before they get drawn to the screen and can attach an iOSLibCIFilter to this.   

## Constructors
**Constructor** (): Creates a new, empty iOSLibSKEffectNode.
  
##Properties  
**BlendMode** As SKBlendMode: Lets you determine the way your node is drawn on screen. Refer to [Apple Documentaton: Blend modes](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/index.html#//apple_ref/c/econst/SKBlendModeAlpha) for the meaning of these values. Default is Alpha.  
  
**CenterFilter** As Boolean: If true and the attached Filter uses an inputCenter parameter, this is automatically set to the center of the node. Default True.  
  
**EnableEffects** As Boolean: If False, the EffectNode is ignored and its contents are drawn without filtering. Default False.  
  
**Filter As iOSLibCIFilter**: Attach a CIFIlter here to make it process the node's content.  
  
**Rasterize** As Boolean: If your node does not change its look often, it may be a way to increase the performance of your game by setting this property to true. The current look will then be cached and the node will not be rendered on each screen update. Will increase memory consumption of course and is not guaranteed to boost game performance. Default False.  
  
**Shader** As iOSLibSKShader: A custom shader you can attach to your Sprite.