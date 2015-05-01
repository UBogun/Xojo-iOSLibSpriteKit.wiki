**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: Complete**, but PreloadAtlases event handler missing and Preload methods untested.

This is an implementation of SKTextureAtlas, a SpriteKit class that is used for handling collections of SKTextures for faster processing. Whenever you use textures that are always used together, you should put them in an Atlas.  
You can create an Atlas file in XCode and load it directly (**untested!**) or create one from images or textures in code.  
  
Please refer to [Apple Dev Docs](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKTextureAtlas/) for further information on SKTextureAtlases.

## Constructors
**Constructor** (atlasName as CFStringRef): Creates a new atlas from an atlas file you copied or dragged into your project.  

**Constructor** (atlasDict as iOSLibDictionary): Creates a new TextureAtlas from a dictionary you pass. This may have different content – please refer to the link above.  
    
## Property
**TextureNames** As iosLibArray: An array of the names of the included textures. iOSLibarray has a _toTextArray_ method which you can use to easily transfer this array to a Xojo Array of Text.    
  
##Methods
**Preload**(): Like SKTextures, TextureAtlases are initialized lazily. This method should init them on call. _Could not try on Simulator!_  
  
**TextureNamed** (TextureName as CFStringRef) As iOSLibSKTrxture: Returns the texture for a name if the atlas contains it.  
  
##Shared Methods
**PreloadTextureAtlases** (Textures As iOSLibArray): Preloads a whole array of TextureAtlases.  
  
##Event
**TextureAtlasLoaded**(): Fires when a _Preload_ method has finished.