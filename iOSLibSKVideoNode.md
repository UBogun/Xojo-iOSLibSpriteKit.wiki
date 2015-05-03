**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: complete**    

A SKVideoNode uses the AV Framework for displaying video content.  

## Constructors
**Constructor** (Player As iOSLibAVPlayer): Creates a new Videonode from an AVPlayer object you initialized.  
  
**Constructor** (VideoFileName As CFStringRef): Creates a new Videonode from the file you copied or dragged into your project.  
  
**Constructor** (VideoURL As iOSLibURL): Creates a new Videonode from an external source.  
  
##Properties  
**AnchorPoint** as NSPoint: The point in node coordinates that corresponds to its position.  
  
**Size** As NSSize: The size of the node in points.
  
##Methods
**Play**(): Plays the video.  
  
**Pause**(): Pauses video playback.