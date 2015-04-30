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
** AntiAliased** as Boolean: Whether the path is smoothed when drawn. Default True.
  
**BlendMode** As SKBlendMode: Lets you determine the way your node is drawn on screen. Refer to [Apple Documentaton: Blend modes](https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKNode_Ref/index.html#//apple_ref/c/econst/SKBlendModeAlpha) for the meaning of these values. Default is Alpha.  
  
**FillColor** As iOSLibColor: The Color that the shape is filled with. Default ClearColor.
 
