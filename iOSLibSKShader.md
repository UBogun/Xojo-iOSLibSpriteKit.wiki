**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKShader, a SpriteKit class used for defining custom shaders. This class holds a OpenGL ES fragment shader and uses the iOSLibSKUniform data object. _OpenGL is completely foreign to me, I could not yet test these functions. Use with care and please inform me in case of problems._   
**iOSLibSKShader is not available for iOS 7; check the _ClassAvailable_ shared property if you program for iOS 7 too.**  

## Constructors
**Constructor**(): Creates a new, empty shader object.  

**Constructor** (Source as CFStringRef): Creates a new shader object using _Sourrce_ as sourcecode.    
  
**Constructor** (Source as CFStringRef, Uniforms As iOSLibArray of iOSLibSKUniform): Creates a new shader object using _Sourrce_ as sourcecode and the SKUniforms for further manipulation. _Please note you can easily create an array of Uniforms by iOSLibMutableArrays _FromiOSObjects_ shared method that takes a comma-separated list of iOSLibObjects._   
  
## Properties
**Source** As Text: The shader's OpenGL ES source code. You can change the code during runtime, but recompiling it might be very expensive in terms of performance.  
  
**Uniforms** As iOSLibArray of iOSLibSKUniform: The SKUniform objects attached to this shader. Each uniform shoul be uniquely named.  
  
## Methods
**AddUniform** (Uniform as iOSLibSKUniform): Adds a uniform to _Uniforms_.  
  
**RemoveUniform** (UniformName as CFStringRef): Removes the named uniform from _Uniforms_.  
  
##Shared Properties
**ClassAvailable** As Boolean: True if the app runs on iOS 8 or later.    