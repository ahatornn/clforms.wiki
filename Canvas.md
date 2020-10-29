### Canvas
[ClForms.Elements.Canvas](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/Canvas.cs)  
Control for drawing some pseudographics chars
```C#
public class Canvas: Control, IElementStyle<Canvas>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> Canvas  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<Canvas\>  

### Examples
<img src="https://github.com/Ahatornn/clforms/blob/master/Images/example_canvas.gif" />  

The following code example creates a Canvas, sets its size, adds event handler for `OnPaint` and adds it to a Panel.
```C#
canvas1 = new Canvas()
{
    Width = 45,
    Height = 15,
};
canvas1.OnPaint += CanvasPaint;
panel1.AddContent(canvas1);
…
private void CanvasPaint(object sender, PaintEventArgs e)
{
    // put your business logic here
}
```
You can find more examples of using the button in [this project](https://github.com/Ahatornn/clforms/tree/master/Examples/Maze/MazeEditor)  

### Remarks
You can't  put any controls into Canvas control. Use `OnPaint` event for draw chars. The **Background** property as default equals `Application.SystemColors.WindowBackground` value. The **Foreground** property as default equals `Application.SystemColors.WindowForeground` value. All values defined in [DefaultSystemColors](https://github.com/Ahatornn/clforms/blob/master/ClForms/Themes/DefaultSystemColors.cs).  

### Constructors
Syntax | Description
--- | --- 
Canvas() | Initialize a new instance Canvas  

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
DesiredSize | [Size](https://github.com/Ahatornn/clforms/wiki/Size) | Gets the size that this element computed during the measure pass of the layout process
DrawingContext | [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) | Gets a value of the drawing context
Foreground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the text of a control
ForegroundIsTransparent | bool | Gets a value indicating whether the Foreground has `Color.NotSet`
Height | int? | Gets or sets the height of the control
Id | long | Gets a value of the control's identifier
IsMeasureValid | bool | Gets a value indicating whether component sizing was performed
IsVisualValid | bool | Gets a value indicating whether the component is being re-rendered
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Margin | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the outer margin of an element
Padding | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets a [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) value that describes the amount of space between a control and its child element
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
Tag | object | Gets or sets the object that contains data about the control  
Width | int? | Gets or sets the width of the control   

### Methods
Syntax | Description
--- | --- 
Arrange([Rect](https://github.com/Ahatornn/clforms/wiki/Rect)) | Positions child elements and determines a size for a `Control`. Parent elements call this method from their `Arrange(Rect)` implementation to form a recursive layout update
InvalidateMeasure() | Invalidates the measurement state (layout) for the element
InvalidateMeasureIfAutoSize() | Invalidates the measurement state (layout) for the element if AutoSize property is true otherwise invalidates the rendering of the element
InvalidateVisual() | Invalidates the rendering of the element, and forces a complete new layout pass. OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) is called after the layout cycle is completed
Measure([Size](https://github.com/Ahatornn/clforms/wiki/Size)) | Updates `DesiredSize` of a `Control`. Parent elements call this method from their own `Measure(Size)` implementations to form a recursive layout update
OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) | Filling a pseudographics drawing context
ParentWindow() | Gets the form the control is in
SetStyle(Action<Control>) | Defines actions with an element style

### Events
Event | Description
--- | --- 
OnAutoSizeChanged | Occurs when the value of the AutoSize property changes
OnBackgroundChanged | Occurs when the value of the Background property changes
OnForegroundChanged | Occurs when the value of the Foreground property changes
OnHeightChanged | Occurs when the value of the Height property changes
OnMarginChanged | Occurs when the value of the Margin property changes
OnPaddingChanged | Occurs when the value of the Padding property changes
**OnPaint** | Occurs when the Canvas control is rendering
OnParentChanged | Occurs when the value of the Parent property changes
OnTagChanged | Occurs when the value of the Tag property changes
OnWidthChanged | Occurs when the value of the Width property changes
