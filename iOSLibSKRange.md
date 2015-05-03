**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: complete**

This is an implementation of SKRange, a SpriteKit helper class for SKConstraints.
SKRanges are used to set limits to a double (or rather CGFloat) value. While there is one constructor expecting a lower and an upper limit, special constructors are available as shared methods too.

## Constructors  
**LowerLimit as Double, UpperLimit as Double**: Returns a new SKRange with both limits set.  
  
### as Shared Methods  
**Unlimited**() As iOSLibSKRange: Returns an unlimited range object.  
  
**WithConstantValue** (ConstantValue As Double): Returns a range object which is set to a constant value.  
  
**WithLowerLimit** (LowerLimit As Double): Returns a range object with only the lower limit set.  

**WithUpperLimit** (UpperLimit As Double): Returns a range object with only the upper limit set.  
  
**WithValueAndVariance** (Value as Double, Variance as Double): Returns a range object with lowerlimit = Value - Variance * 0.5; upperlimit = value + Variance * 0.5.  
  
## Properties  
**LowerLimit** As Double: The lower limit of the range.  
  
**UpperLimit** As Double: The upper limit of the range.  