### CheckBoxGroup
[ClForms.Elements.CheckBoxGroup](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/CheckBoxGroup.cs)  
A group of related but mutually exclusive checkbox buttons
```C#
public class CheckBoxGroup: GroupItemControl, IElementStyle<CheckBoxGroup>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [BaseFocusableControl](https://github.com/Ahatornn/clforms/wiki/BaseFocusableControl) -> [GroupItemControl](https://github.com/Ahatornn/clforms/wiki/GroupItemControl) -> CheckBoxGroup  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<CheckBoxGroup\>  

### Examples
<img src="https://github.com/Ahatornn/clforms/blob/master/Images/example_checkboxgroup.gif" />  

The following code example creates a CheckBoxGroup, sets its Text property to "CheckBoxGroup panel" AutoSize to `false`, and adds event handler `OnSelectedCheckedChanged`
```C#
var cbg1 = new CheckBoxGroup()
{
    Text = "CheckBoxGroup panel",
    AutoSize = false,
};
cbg1.OnSelectedCheckedChanged += SelectedCheckedHandler;
panel1.AddContent(cbg1);
…
private void SelectedCheckedHandler(object sender, SelectedItemCheckedEventArgs e)
{
    // put your business logic here
}
```
You can find more examples of using the button in [this project](https://github.com/Ahatornn/clforms/tree/master/Examples/Elements/ButtonsApp/Forms)  

### Remarks
A CheckBox can be clicked by using ENTER key, or SPACEBAR if the button has focus.  
The **Background** property as default equals `Color.NotSet` value (transparent). The **Foreground** property as default equals `Application.SystemColors.ButtonText` value. All values defined in [DefaultSystemColors](https://github.com/Ahatornn/clforms/blob/master/ClForms/Themes/DefaultSystemColors.cs).  
The `ThreeState` property determines whether the control supports two or three states. Use the Checked property to get or set the value of a two-state CheckBox control and use the `CheckState` property to get or set the value of a three-state CheckBox control.
> If the ThreeState property is set to true, the Checked property will return true for either a checked or indeterminate state.  

### Constructors
Syntax | Description
--- | --- 
CheckBoxGroup() | Initialize a new CheckBoxGroup instance

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
BorderChars | [BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) | Gets or sets the [BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) that draws the border characters
BorderColor | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets the [Color](https://github.com/Ahatornn/clforms/wiki/Color) that draws the border color
BorderThickness | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the relative frame [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) of a GroupItemControl
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
Columns | int | Gets or sets the number of columns in the switch group
DesiredSize | [Size](https://github.com/Ahatornn/clforms/wiki/Size) | Gets the size that this element computed during the measure pass of the layout process
DisabledBackground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value to display of background when the control is disabled
DisabledForeground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value to display of text color when the control is disabled
DrawingContext | [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) | Gets a value of the drawing context
FocusBackground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Focused component background color
FocusForeground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Focused component text color
Foreground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the text of a control
ForegroundIsTransparent | bool | Gets a value indicating whether the Foreground has `Color.NotSet`
Height | int? | Gets or sets the height of the control
Id | long | Gets a value of the control's identifier
IsDisabled | bool | Gets or sets a value indicating whether the control cannot respond to user interaction
IsFocus | bool | Gets or sets focus value of component
IsMeasureValid | bool | Gets a value indicating whether component sizing was performed
IsVisualValid | bool | Gets a value indicating whether the component is being re-rendered
Items | [GroupItemCollection](https://github.com/Ahatornn/clforms/wiki/GroupItemCollection) | Gets all elements in GroupItemControl
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Margin | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the outer margin of an element
Padding | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets a [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) value that describes the amount of space between a control and its child element
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
**SelectedIndexes** | IEnumerable\<int\> | Gets or sets the zero-based index of the all selected items in a CheckBoxGroup
TabIndex | int | Gets or sets the sequence for moving the TAB key between the controls inside the container
TabStop | bool | Gets or sets a value indicating whether the user can focus on the given control using the TAB key
Tag | object | Gets or sets the object that contains data about the control  
Text | string | Gets or sets the text associated with this control
TextAlignment | [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) | Gets or sets the horizontal alignment of the text associated with this control
**this[int index]** | [CheckState](https://github.com/Ahatornn/clforms/wiki/CheckState) | Gets or sets the CheckState of specified item by index
Width | int? | Gets or sets the width of the control

### Methods
Syntax | Description
--- | --- 
Arrange([Rect](https://github.com/Ahatornn/clforms/wiki/Rect)) | Positions child elements and determines a size for a `Control`. Parent elements call this method from their `Arrange(Rect)` implementation to form a recursive layout update
CanFocus() | Indicates whether component focus can be set
**CheckAll()** | Checks all the items in the CheckBoxGroup
InputAction(ConsoleKeyInfo) | Handles a keystroke
InvalidateMeasure() | Invalidates the measurement state (layout) for the element
InvalidateMeasureIfAutoSize() | Invalidates the measurement state (layout) for the element if AutoSize property is true otherwise invalidates the rendering of the element
InvalidateVisual() | Invalidates the rendering of the element, and forces a complete new layout pass. OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) is called after the layout cycle is completed
Measure([Size](https://github.com/Ahatornn/clforms/wiki/Size)) | Updates `DesiredSize` of a `Control`. Parent elements call this method from their own `Measure(Size)` implementations to form a recursive layout update
OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) | Filling a pseudographics drawing context
ParentWindow() | Gets the form the control is in
SetFocus() | Sets input focus to current item
SetStyle(Action<Control>) | Defines actions with an element style
**UncheckAll()** | Uncheck all the items in the CheckBoxGroup

### Events
Event | Description
--- | --- 
OnAutoSizeChanged | Occurs when the value of the AutoSize property changes
OnBackgroundChanged | Occurs when the value of the Background property changes
OnDisabledBackgroundChanged | Occurs when the value of the DisabledBackground property changes
OnDisabledChanged | Occurs when the value of the IsDisabled property changes
OnDisabledForegroundChanged | Occurs when the value of the DisabledForeground property changes
OnBorderCharsChanged | Occurs when the value of the BorderChars property changes
OnBorderColorChanged | Occurs when the value of the BorderColor property changes
OnBorderThicknessChanged | Occurs when the value of the BorderThickness property changes
OnColumnsChanged | Occurs when the value of the Columns property changes
OnEnter | Input focus event
OnFocusBackgroundChanged | Occurs when the value of the FocusBackground property changes
OnFocusChanged | Occurs when the value of the IsFocus property changes
OnFocusForegroundChanged | Occurs when the value of the FocusForeground property changes
OnForegroundChanged | Occurs when the value of the Foreground property changes
OnHeightChanged | Occurs when the value of the Height property changes
OnLeave | Input focus loss event
OnMarginChanged | Occurs when the value of the Margin property changes
OnPaddingChanged | Occurs when the value of the Padding property changes
OnParentChanged | Occurs when the value of the Parent property changes
**OnSelectedCheckedChanged** | Occurs when the selected item changes state
OnTabIndexChanged | Occurs when a property value of TabIndex changes
OnTabStopChanged | Occurs when a property value of TabStop changes
OnTagChanged | Occurs when the value of the Tag property changes
OnTextAlignmentChanged | Occurs when the value of the TextAlignment property changes
OnTextChanged | Occurs when the value of the Text property changes
OnWidthChanged | Occurs when the value of the Width property changes