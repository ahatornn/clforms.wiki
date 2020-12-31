### Panel
[ClForms.Elements.Panel](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/Panel.cs)  
Used to group collections of controls
```C#
public class Panel: SingleContentControl, IElementStyle<Panel>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) -> [SingleContentControl](https://github.com/Ahatornn/clforms/wiki/SingleContentControl) -> Panel  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<Panel\>  

### Examples
<img src="https://github.com/Ahatornn/clforms/blob/master/Images/example_panel.gif" />  

The following code example creates a Panel control and adds a Label.
```C#
var targetPanel = new Panel()
{
    VerticalContentAlignment = VerticalAlignment.Center,
    HorizontalContentAlignment = HorizontalAlignment.Center,
    Background = Color.DarkMagenta,
};
targetPanel.AddContent(new Label("Content")
{
    Background = Color.Magenta,
    Foreground = Color.White,
});
```
You can find more examples of using the CheckBoxGroup in [this project](https://github.com/Ahatornn/clforms/tree/master/Examples/Elements/PanelsApp)  

### Remarks
A Panel is a control that contains other control. If You want to group collections of controls use [CheckBoxGroup](https://github.com/Ahatornn/clforms/wiki/CheckBoxGroup), [RadioGroup](https://github.com/Ahatornn/clforms/wiki/RadioGroup), [DockPanel](https://github.com/Ahatornn/clforms/wiki/DockPanel) or [StackPanel](https://github.com/Ahatornn/clforms/wiki/StackPanel).  
The Panel control does not display a caption. If you need a control similar to a Panel that can display a caption, see the [GroupBox](https://github.com/Ahatornn/clforms/wiki/GroupBox) control.

### Constructors
Syntax | Description
--- | --- 
Panel() | Initialize a new Panel instance

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
Content | [Control](https://github.com/Ahatornn/clforms/wiki/Control) | Child control
DesiredSize | [Size](https://github.com/Ahatornn/clforms/wiki/Size) | Gets the size that this element computed during the measure pass of the layout process
DrawingContext | [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) | Gets a value of the drawing context
Foreground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the text of a control
ForegroundIsTransparent | bool | Gets a value indicating whether the Foreground has `Color.NotSet`
Height | int? | Gets or sets the height of the control
**HorizontalContentAlignment** | [HorizontalAlignment](https://github.com/Ahatornn/clforms/wiki/HorizontalAlignment) | Gets or sets the horizontal alignment of the control's content
Id | long | Gets a value of the control's identifier
IsMeasureValid | bool | Gets a value indicating whether component sizing was performed
IsVisualValid | bool | Gets a value indicating whether the component is being re-rendered
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Margin | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the outer margin of an element
Padding | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets a [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) value that describes the amount of space between a control and its child element
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
Tag | object | Gets or sets the object that contains data about the control  
**VerticalContentAlignment** | [VerticalAlignment](https://github.com/Ahatornn/clforms/wiki/VerticalAlignment) | Gets or sets the vertical alignment of the control's content
Width | int? | Gets or sets the width of the control

### Methods
Syntax | Description
--- | --- 
AddContent([Control](https://github.com/Ahatornn/clforms/wiki/Control) content) | Adds the specified control to the control collection
Arrange([Rect](https://github.com/Ahatornn/clforms/wiki/Rect)) | Positions child elements and determines a size for a `Control`. Parent elements call this method from their `Arrange(Rect)` implementation to form a recursive layout update
InvalidateMeasure() | Invalidates the measurement state (layout) for the element
InvalidateMeasureIfAutoSize() | Invalidates the measurement state (layout) for the element if AutoSize property is true otherwise invalidates the rendering of the element
InvalidateVisual() | Invalidates the rendering of the element, and forces a complete new layout pass. OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) is called after the layout cycle is completed
Measure([Size](https://github.com/Ahatornn/clforms/wiki/Size)) | Updates `DesiredSize` of a `Control`. Parent elements call this method from their own `Measure(Size)` implementations to form a recursive layout update
OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) | Filling a pseudographics drawing context
ParentWindow() | Gets the form the control is in
RemoveContent([Control](https://github.com/Ahatornn/clforms/wiki/Control) content) | Remove the specified control to the control collection
SetStyle(Action<Control>) | Defines actions with an element style

### Events
Event | Description
--- | --- 
OnAutoSizeChanged | Occurs when the value of the AutoSize property changes
OnBackgroundChanged | Occurs when the value of the Background property changes
OnForegroundChanged | Occurs when the value of the Foreground property changes
OnHeightChanged | Occurs when the value of the Height property changes
**OnHorizontalContentAlignmentChanged** | Occurs when the value of the HorizontalContentAlignment property changes
OnMarginChanged | Occurs when the value of the Margin property changes
OnPaddingChanged | Occurs when the value of the Padding property changes
OnParentChanged | Occurs when the value of the Parent property changes
OnTagChanged | Occurs when the value of the Tag property changes
**OnVerticalContentAlignmentChanged** | Occurs when the value of the VerticalContentAlignment property changes
OnWidthChanged | Occurs when the value of the Width property changes