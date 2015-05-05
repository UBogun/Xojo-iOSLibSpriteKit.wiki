**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKRegion, the iOS native class for defining regions, especially those for the regions being affected by a SKFieldNode.  
**Like FieldNodes, Regions are not available on iOS 7!**  
  
## Constructors
**Constructor**(): Creates a new, infite region.  

**Constructor** (aSize As NSSize): Creates a new rectangular region.  
    
**Constructor** (Radius As Single): Creates a new circular region.  
  
**Constructor** (Path As iOSLibCGPath): Creates a new region with a custom shape.  
  
## Properties  
**InverseRegion** As iOSLibSKRegion (read-only): The inverted region.  
  
**Path** As iOSLibCGPath (read-only): The path that defines the region.  
  
## Methods    
**ContainsPoint** (aPoint As NSPoint) As Boolean: Returns True if the Region contains aPoint.    
  
**DifferenceRegion** (SubtractRegion As iOSLibSKRegion): Returns the original Region minus SubtractRegion.
  
**UniteRegions** (Region As iOSLibSKRegion): Returns the combination of both Regions.
  
## Shared Properties  
**ClassAvailable** As Boolean (read-only): True if the app is running on iOS 8 or above.