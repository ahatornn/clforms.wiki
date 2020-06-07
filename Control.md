### Control
This is the base class for kernel level implementations that are based on the CommandLine Forms elements and basic presentation characteristics
```C#
public abstract class Control: IElementStyle<Control>, IDisposable
```
### Constructors
Syntax | Description
--- | --- 
Control() | Initialize a new instance Control  

### Properties
Name | Type | Description
--- | --- | --- 
Id | long | Gets a value of the control's identifier
IsMeasureValid | bool | Gets a value indicating whether component sizing was performed
IsVisualValid | bool | Gets a value indicating whether the component is being re-rendered
DesiredSize | [Size](https://github.com/Ahatornn/clforms/wiki/Size) | Gets the size that this element computed during the measure pass of the layout process
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
DrawingContext | [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) | Gets a value of the drawing context
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
ForegroundIsTransparent | bool | Gets a value indicating whether the Foreground has `Color.NotSet`
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
Padding | Thickness | Gets or sets a Thickness value that describes the amount of space between a control and its child element