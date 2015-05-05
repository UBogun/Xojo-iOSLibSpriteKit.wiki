**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKUniform, a SpriteKit class that is used by SKShaders. This class is fairly untested and I am not certain about the data structures being used, especially for the matrix types. Please report every problem you should encounter with it so I can fix it.  
**iOSLibSKUniform is not available for iOS 7; check the _ClassAvailable_ shared property if you program for iOS 7 too.**  
  
_SKUniform objects are bound to their UniformType once it is set._   

## Constructors
**Constructor** (Name as CFStringRef): Creates a new SKUinform with its _Name_ property set to Name_.  

**Constructor** (Name as CFStringRef, value as Single): Creates a new SKUinform with _UniformType_ Float and its _Name_ property set to Name_.  
  
**Constructor** (Name as CFStringRef, value as Vector_Float2/3/4): Creates a new SKUinform with _UniformType_ Vector_Float2, 3 or 4 and its _Name_ property set to Name_.   
  
**Constructor** (Name as CFStringRef, value as Vector_Matrix2/3/4): Creates a new SKUinform with _UniformType_ Vector_Matrix2, 3 or 4 and its _Name_ property set to Name_.   
  
**Constructor** (Name as CFStringRef, value as iOSLibSKTexture): Creates a new SKUinform with _UniformType_ Texture and its _Name_ property set to Name_.  
  
## Properties
_The value properties (FloatValue, VectorMatrix2/3/4value, FloatVector2/3/4value only return a value if the object's UnformType_ is of the respective type. They can only be changed for the appropriate _UniformType_ or if the type is unknown. In the latter case, the _UniformType_ gets set accordingly.  
  
**FloatMatrixValue2/3/4** As Vector_Matrix2/3/4: The respective Matrixvalue if the object is of a Matrix type. 
  
**FloatValue** As Single: The value as Single if the object is of a UnformType Float. 
  
**FloatVector2/3/4Value** As Vector_Float2/3/4: The value as Vector_Float2/3/4 value if the object is of a UnformType Vector2/3/4. 
  
**Name** As Text (read-only): The name you set while creating the object.  
  
**TextureValue** As iOSLibSKTexture: The texture value if the object is of _UniformType_ Texture.  
    
**UniformType** As SKUniformType (read-only): The type of the object, automatically set during creation time or with the first assignment of a value.

##Shared Properties
**ClassAvailable** As Boolean: True if the app runs on iOS 8 or later.    