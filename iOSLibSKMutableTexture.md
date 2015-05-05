**Inherits from [iOSLibSKTexture](https://github.com/UBogun/Xojo-iOSLibSpriteKit/wiki/iOSLibSKTexture)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKMutableTexture, a SpriteKit subclass of SKTexture with, like the name suggests, mutable = changeable content.  
**Please note that in contrast to iOSLibSKTexture this class is not available on iOS 7!**

## Constructors
**Constructor** (aSize as NSSize): Creates a new empty texture with a certain size.  

**Constructor** (aSize as NSSize, Format As Pixelformat): Creates a new empty texture with a certain size and Pixelformat.  
  
##Method
**ModifyPixelData** (Block as iOSBlock): A texture can only be changed during certain phases of a screen update cycle. Provide this method with a code block that takes the available PixelData as a Ptr to the start of the texture and a UInteger for the length of the pixel date in Bytes. I have provide you with a Template but did not text it yet.
  
##Shared Method
**ClassAvailable** As Boolean (read-only): True if the app runs on iOS 8 or later.