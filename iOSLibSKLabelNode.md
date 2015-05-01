**Inherits from [iOSLibSKNode](https://github.com/UBogun/Xojo-iOSLibWithSpriteKit/wiki/iOSLibSKNode)**  
**Memory leak check: not yet done**  
**Status: complete**    

A SKLabelNode is used to draw text content on a SKScene.    

## Constructor
**Constructor** (aText as CFStringRef, _opt._ FontName as text = ""): Creates a SKLabelNode containing aText and in the font – if none is defined, uses the system font.  
  
##Properties  
**BlendColor** As iOSLibColor: Sets the blend color which you can overlay gradually via _ColorBlendFactor._  
  
**BlendMode** As SKBlendMode: Lets you select between Alpha, Add, Subtract, Multiply, Multiply x 2, Screen and Replace screen blend methods.  
  
**Caption** As Text: The text of the labelnode.  
  
**ColorBlendFactor** As Double: The degree to which _BlendColor_ is overlayed. Ranges between 0.0 and 1.0.  
  
**FontColor** As iOSLibColor: The normal color of the text.  
  
**FontName** As Text: The fontname of the text.  
  
**FontSize** As Double: You name it! Default is 32 pt.  
  
**HorizontalAlignment** As SKLabelHorizontalAlignmentMode: Center, Left or Right. Default is Center.  
  
**VerticalAlignment** As SKLabelVerticalAlignmentMode: Baseline, Center, Top or bottom. Default is Baseline.  
