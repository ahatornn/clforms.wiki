### Grid
Defines a flexible grid area that consists of columns and rows
```C#
public class Grid: MultipleContentControl, IElementStyle<Grid>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) -> [MultipleContentControl](https://github.com/Ahatornn/clforms/wiki/MultipleContentControl) -> Grid  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<Grid\>  

### Constructors
Syntax | Description
--- | --- 
Grid() | Initialize a new Grid instance

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
**BorderChars** | [GridBorderChars](https://github.com/Ahatornn/clforms/wiki/GridBorderChars) | Gets or sets a value of border chars
**BorderColor** | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value of the grid border
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
**ColumnCount** | int | Get of the column count
**ColumnDefinitions** | [GridColumnDefinitionCollection](https://github.com/Ahatornn/clforms/wiki/GridColumnDefinitionCollection) | Gets a [GridColumnDefinitionCollection](https://github.com/Ahatornn/clforms/wiki/GridColumnDefinitionCollection) defined on this instance of Grid
ContentCount | int | Gets the number of elements contained in the current control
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
**RowCount** | int | Get of the row count
**RowDefinitions** | [GridRowDefinitionCollection](https://github.com/Ahatornn/clforms/wiki/GridRowDefinitionCollection) | Gets a [GridRowDefinitionCollection](https://github.com/Ahatornn/clforms/wiki/GridRowDefinitionCollection) defined on this instance of Grid
**ShowGridLine** | bool | Gets or sets a value that indicates whether grid lines are visible within this Grid
Tag | object | Gets or sets the object that contains data about the control  
Width | int? | Gets or sets the width of the control

### Methods
Syntax | Description
--- | --- 
AddContent([Control](https://github.com/Ahatornn/clforms/wiki/Control) content) | Adds the specified control to the control collection
**AddContent([Control](https://github.com/Ahatornn/clforms/wiki/Control) content, int column, int row, int columnSpan, int rowSpan, [HorizontalAlignment](https://github.com/Ahatornn/clforms/wiki/HorizontalAlignment) horizontal, [VerticalAlignment](https://github.com/Ahatornn/clforms/wiki/VerticalAlignment) vertical)** | Adds content to a table cell
Arrange([Rect](https://github.com/Ahatornn/clforms/wiki/Rect)) | Positions child elements and determines a size for a `Control`. Parent elements call this method from their `Arrange(Rect)` implementation to form a recursive layout update
InvalidateMeasure() | Invalidates the measurement state (layout) for the element
InvalidateVisual() | Invalidates the rendering of the element, and forces a complete new layout pass. OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) is called after the layout cycle is completed
Measure([Size](https://github.com/Ahatornn/clforms/wiki/Size)) | Updates `DesiredSize` of a `Control`. Parent elements call this method from their own `Measure(Size)` implementations to form a recursive layout update
OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) | Filling a pseudographics drawing context
ParentWindow() | Gets the form the control is in
**RemoveAllContent()** | Removes all items from the control collection
RemoveContent([Control](https://github.com/Ahatornn/clforms/wiki/Control) content) | Remove the specified control to the control collection
SetStyle(Action<Control>) | Defines actions with an element style

### Events
Event | Description
--- | --- 
OnAutoSizeChanged | Occurs when the value of the AutoSize property changes
OnBackgroundChanged | Occurs when the value of the Background property changes
**OnBorderCharsChanged** | Occurs when the value of the BorderChars property changes
**OnBorderColorChanged** | Occurs when the value of the BorderColor property changes
OnForegroundChanged | Occurs when the value of the Foreground property changes
OnHeightChanged | Occurs when the value of the Height property changes
OnMarginChanged | Occurs when the value of the Margin property changes
OnPaddingChanged | Occurs when the value of the Padding property changes
OnParentChanged | Occurs when the value of the Parent property changes
**OnShowGridLineChanged** | Occurs when the value of the ShowGridLine property changes
OnTagChanged | Occurs when the value of the Tag property changes
OnWidthChanged | Occurs when the value of the Width property changes