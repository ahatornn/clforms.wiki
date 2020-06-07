### CheckBox
Represents a control to give the user an option, such as true/false or yes/no
```C#
public class CheckBox: ButtonBase, IElementStyle<CheckBox>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [BaseFocusableControl](https://github.com/Ahatornn/clforms/wiki/BaseFocusableControl) -> [ButtonBase](https://github.com/Ahatornn/clforms/wiki/ButtonBase) -> Button  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<CheckBox\>  

### Constructors
Syntax | Description
--- | --- 
CheckBox() | Initialize a new CheckBox instance
CheckBox(string text) | Initialize a new CheckBox instance with specified text

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
**CheckState** | [CheckState](https://github.com/Ahatornn/clforms/wiki/CheckState) | Gets or sets the state of the CheckBox
**Checked** | bool | Gets or set a value indicating whether the CheckBox is in the checked state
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
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Margin | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the outer margin of an element
Padding | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets a [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) value that describes the amount of space between a control and its child element
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
TabIndex | int | Gets or sets the sequence for moving the TAB key between the controls inside the container
TabStop | bool | Gets or sets a value indicating whether the user can focus on the given control using the TAB key
Tag | object | Gets or sets the object that contains data about the control  
Text | string | Gets or sets the text associated with this control
TextAlignment | [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) | Gets or sets the horizontal alignment of the contents of the text  
**ThreeState** | bool | Gets or sets a value indicating whether the CheckBox will allow three check states rather than two
Width | int? | Gets or sets the width of the control
WordWrap | bool | Indicates whether a multiline text box control automatically wraps words to the beginning of the next line when necessary