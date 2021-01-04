### StatusBar
[ClForms.Elements.StatusBar](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/StatusBar.cs)  
Represents a Windows status bar control
```C#
public class StatusBar: DockPanel, IElementStyle<StatusBar>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) -> [MultipleContentControl](https://github.com/Ahatornn/clforms/wiki/MultipleContentControl) -> [DockPanel](https://github.com/Ahatornn/clforms/wiki/DockPanel) -> StatusBar  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<StatusBar\>

### Examples
<img src="https://github.com/Ahatornn/clforms/blob/master/Images/example_statusBar.gif" />  

The following code example creates a StatusBar control with buttons.
```C#
var statusBar1 = new StatusBar();
statusBar1.AddHelpButton();
statusBar1.AddContent(new GlyphLabel("[↔↕]", "Move") { GlyphForeground = Color.DarkBlue });
statusBar1.AddContent(new GlyphLabel("[Space]", "Set") { GlyphForeground = Color.DarkBlue });
statusBar1.AddContent(new GlyphLabel("[Del]", "Remove") { GlyphForeground = Color.DarkBlue });
statusBar1.AddContent(new Label("X=1, Y=1"), Dock.Right);
StatusBar = statusBar1;
```
You can find more examples of using the StatusBar in [this project](https://github.com/Ahatornn/clforms/tree/master/Examples/Maze/MazeEditor)  

### Remarks
The default StatusBar has no buttons. To add panels to a StatusBar you can use the AddContent method. To append Help button use AddHelpButton method.


### Constructors
Syntax | Description
--- | --- 
StatusBar() | Initialize a new StatusBar instance

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
ContentCount | int | Gets the number of elements contained in the current control
DesiredSize | [Size](https://github.com/Ahatornn/clforms/wiki/Size) | Gets the size that this element computed during the measure pass of the layout process
DrawingContext | [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) | Gets a value of the drawing context
Foreground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the text of a control
ForegroundIsTransparent | bool | Gets a value indicating whether the Foreground has `Color.NotSet`
Height | int? | Gets or sets the height of the control
Id | long | Gets a value of the control's identifier
IsMeasureValid | bool | Gets a value indicating whether component sizing was performed
IsVisualValid | bool | Gets a value indicating whether the component is being re-rendered
LastChildFill | bool | Gets or sets a value that indicates whether the last child element within a DockPanel stretches to fill the remaining available space
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Margin | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the outer margin of an element
**MnemonicForeground** | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value indicating the color of the assigned character associated with accessing the buttons
Padding | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets a [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) value that describes the amount of space between a control and its child element
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
Tag | object | Gets or sets the object that contains data about the control  
Width | int? | Gets or sets the width of the control

### Methods
Syntax | Description
--- | --- 
**AddButton(string text, [StatusBarShortcutKey](https://github.com/Ahatornn/clforms/wiki/StatusBarShortcutKey) shortcutKey, Action action)** | Adds a button to the status bar panel with function key access
**AddButton(string text, [StatusBarShortcutKey](https://github.com/Ahatornn/clforms/wiki/StatusBarShortcutKey) shortcutKey, Action action, [Dock](https://github.com/Ahatornn/clforms/wiki/Dock) dock)** | Adds a button to the status bar panel with function key access and the [Dock](https://github.com/Ahatornn/clforms/wiki/Dock) property value
AddContent([Control](https://github.com/Ahatornn/clforms/wiki/Control) content) | Adds the specified control to the control collection
**AddHelpButton(string text)** | Adds a help button to the status bar panel with a standard help window. Default value of the text is "Help"
**AddLabel(string text)** | Adds a label with default values and the specified text
**AddLabel(string text, [Dock](https://github.com/Ahatornn/clforms/wiki/Dock) dock)** | Adds a label with default values and the specified text and the [Dock](https://github.com/Ahatornn/clforms/wiki/Dock) property value
Arrange([Rect](https://github.com/Ahatornn/clforms/wiki/Rect)) | Positions child elements and determines a size for a `Control`. Parent elements call this method from their `Arrange(Rect)` implementation to form a recursive layout update
**FindAndClick(ConsoleKeyInfo keyInfo)** | Trying to find an item associated with the specified ConsoleKeyInfo
GetDock([Control](https://github.com/Ahatornn/clforms/wiki/Control)) | Get of the [Dock](https://github.com/Ahatornn/clforms/wiki/Dock) value for a specified control
InvalidateMeasure() | Invalidates the measurement state (layout) for the element
InvalidateMeasureIfAutoSize() | Invalidates the measurement state (layout) for the element if AutoSize property is true otherwise invalidates the rendering of the element
InvalidateVisual() | Invalidates the rendering of the element, and forces a complete new layout pass. OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) is called after the layout cycle is completed
Measure([Size](https://github.com/Ahatornn/clforms/wiki/Size)) | Updates `DesiredSize` of a `Control`. Parent elements call this method from their own `Measure(Size)` implementations to form a recursive layout update
OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) | Filling a pseudographics drawing context
ParentWindow() | Gets the form the control is in
RemoveAllContent() | Removes all items from the control collection
RemoveContent([Control](https://github.com/Ahatornn/clforms/wiki/Control)) | Remove the specified control to the control collection
SetDock([Control](https://github.com/Ahatornn/clforms/wiki/Control), [Dock](https://github.com/Ahatornn/clforms/wiki/Dock)) | Set of the [Dock](https://github.com/Ahatornn/clforms/wiki/Dock) value for a specified control
SetStyle(Action<Control>) | Defines actions with an element style

### Events
Event | Description
--- | --- 
OnAutoSizeChanged | Occurs when the value of the AutoSize property changes
OnBackgroundChanged | Occurs when the value of the Background property changes
OnForegroundChanged | Occurs when the value of the Foreground property changes
OnHeightChanged | Occurs when the value of the Height property changes
OnLastChildFillChanged | Occurs when the value of the LastChildFill property changes
OnMarginChanged | Occurs when the value of the Margin property changes
**OnMnemonicForegroundChanged** | Occurs when the value of the MnemonicForeground property changes
OnPaddingChanged | Occurs when the value of the Padding property changes
OnParentChanged | Occurs when the value of the Parent property changes
OnTagChanged | Occurs when the value of the Tag property changes
OnWidthChanged | Occurs when the value of the Width property changes