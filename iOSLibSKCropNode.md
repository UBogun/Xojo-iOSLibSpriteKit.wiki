**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: complete**    

A SKCropNode crops the pixels drawn by its children so that only some of them are rendered. You can use a SKCropNode for masking and implementing controls and game indicators.    

## Constructor
**Constructor** (): Creates a new, empty iOSLIbSKCropNode.
  
##Property  
**MaskNode** As iOSLibSKNode: Set this property to a node that is not child of another node (but which may have children). Any mask alpha value of less than 0.05 will be cropped from the Node.  