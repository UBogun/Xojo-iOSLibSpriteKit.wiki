**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: fairly complete**, Shader missing because there is no SKShader class yet.    

A SKShapeNode is a node subclass used for drawing geometric shapes.  

## Constructors
_There is no single constructur for this class. Too many similar parameters would have meant to create a lot of subclasses, and we already have that many Node subclasses!. Instead, there is only one iOSLibSKShapeNode class now without any usual constructor but with shared method constructors. The way to use it in Xojo is like_   
`Dim myRectNode As iOSLibSKShapeNode = iOSLibSKShapeNode.Rect (aRect)`     
 
**Circle** (Radius As Double): Creates a new circular shapenode.
  
**Ellipse** (Size As NSSize): Creates a shapenode with an ellipse that fills the size dimensions.  
  
**Ellipse** (Rect As NSRect): Creates a shapenode with an ellipse that fills the bounds of a rectangle.  
  
**FromPoints** (PointArray As iOSLibArray Of NSPoint, _opt._ Count As UInteger = 0): Creates a shape consisting of points connected by lines. If you define count, only the count number of points are used.  
  
**FromPoints** (ParamArray Points() As NSPoint): Convenience construction method that takes the points as a comma-separated list.  
  
**FromSplinePoints** (PointArray As iOSLibArray Of NSPoint, _opt._ Count As UInteger = 0): Similar to FromPoints, but uses splines to connect the points. If you define count, only the count number of points are used.   
  
**FromSplinePoints** (ParamArray Points() As NSPoint): Convenience construction method that takes the points as a comma-separated list.  

**Path** (aPath As iOSLibCGPath, _opt._ Centered As Boolean = False): Creates a shapenode from a CGPath. If Centered is True, the path is translated so that the center of the path’s bounding box is at the node’s origin; otherwise the path is relative to the node’s origin.  
  
**Rect** (aRect As NSRect): Creates a rectangular shapenode.  
  
**Rect** (ASize As NSSize): Creates a rectangular shapenode whose dimensions match size.
  
**RoundRect** (aRect As NSRect, Cornerradius As Boule): Creates a rectangular shapenode with rounded corners.  
  
**RoundRect** (ASize As NSSize): Creates a rectangular shapenode with rounded corners whose dimensions match size.


##Properties  
**Anchorpoint** as NSPoint: The point in the sprite's coordinate system (between 0;0 and 1;1) that defines "it's" point with respect to its position. Usually in the center (0.5; 0.5)  
  
**BlendColor** As iOSLibColor: A Color that is blended to the texture of your sprite.  
  
**BlendMode** As SKBlendMode: Lets you determine the way your node is drawn on screen. Refer to [Apple Documentaton: Blend modes](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/index.html#//apple_ref/c/econst/SKBlendModeAlpha) for the meaning of these values. Default is Alpha.  
  
**CenterRect** As NSRect: Defines what portions of your texture are used to fill the sprite. With the default value of (0; 0), (1; 1), the whole texture is scaled. If you define a Rect inside the bounds, the corners will not be stretched but the center inside this rect and the sections between the corners.    
  
**ColorBlendFactor** As Double: Determines how much of a _BlendColor_ is added to the texture. Takes values between 0 and 1.  
  
**LightingBitMask** As UInt32: Like the PhysicsBody bitmasks, this value is used by lighting objects to see if the sprite reacts on its light by checking this value against the light's bitmask setting.  
  
**NormalTexture** As iOSLibSKTexture: With a NormalTexture, you can add perspective to your sprite by 3D lighting. Please refer to [Apple Dev Docs](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKTexture_Ref/index.html#//apple_ref/doc/uid/TP40013027-CH1-SW28) on how to create one.  
  
**ShadowCastBitMask** As UInt32: Another BitMask determining if the sprite casts a shadow.  
  
**ShadowedBitMask** As UInt32: Another BitMask determining if a light can cast a shadow on the sprite.

**Size** As NSSize: The size of the node.  
  
**Texture** As iOSLibSKTexture: The texture that is used to draw the sprite (if it's not a simple colored sprite).