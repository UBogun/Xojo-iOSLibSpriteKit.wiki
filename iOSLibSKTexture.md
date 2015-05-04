**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: fairly complete**, TextureFromData constructors missing.

This is an implementation of SKTexture, a SpriteKit class that can be applied to SpriteNodes and ShapeNodes or particles created by EmitterNodes. A texture object manages the texture data and graphics resources needed to render the image and prepares this data for fast rendering.  
Please refer to [Apple Dev Docs](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKTexture_Ref/) for further information on SKTextures.

## Constructors
**Constructor** (anImage as iosLibCGImage): Creates a new texture from a CGImage.  

**Constructor** (anImage as iOSLibImage): Creates a new texture from the image.  
  
**Constructor** (ImageName as CFStringRef): Creates a new texture from the imagename of an image copied or dragged into your project.   
  
**Constructor** (aTexture as iOSLibSKTexture, aRect as NSRect): Creates a new texture by a rectangular segment of another one.  
  
## Properties
**Size** As NSSize: The dimension of the texture in points. Calling this property also loads a texture that was created from an image file.    
  
**TextureRect** As NSRect: A rectangle in unit coordinate space that defines the portion of the texture used to render its image.  
  
**UsesMipMaps** As Boolean: When set to True, SpriteKit creates mipmaps on the texture. They increase memory consumption but can improve rendering quality when the texture is reduced in size.  
_You can only request mipmaps if both of the texture's dimensions are a power of two._
  
**FilteringMode** As SKTextureFilteringMode (read-only): Select between nearest neighbor and linear interpolation when the texture is not drawn in its native size.  

##Methods
**Preload**(): Textures are initialized lazily: The first time they are really being used. If you want to preload them, use this method. Fires a _TextureLoaded_ event on completion.  
_In my experiments this method crashes on iOS Simulator._
  
**TextureByApplyingCIFilter** (Filter as iOSLibCIFilter) As iOSLibSKTexture: Creates a new texture from the current by applying a CIFilter to it.  
  
##Shared Methods
**NoiseTexture** (Smoothness as Double, Size as NSSize, _opt._ grayscale as boolean = false) As iOSLibSKTexture: Creates a new texture by generating noise data. _Smoothness_ must be between 0.0 and 1.0, _Size_ is the resulting size of the texture. If _GrayScale_ is True, creates a grayscale noise texture.  
  
**PreloadTextures** (textures as ioslibarray): Textures are initialized lazily: The first time they are really being used. If you want to preload them, use this method on an array of them.  
_In my experiments this method crashes on iOS Simulator._
  
**TextureArray** (ParamArray ImageNames() As Text) As iOSLibMutableArray: Creates an array of textures from comma-separated Imagenames.  
  
##Event
**TextureLoaded**(): An event being fired after a _Preload_ method completed.
  