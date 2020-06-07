### Button
Represents a common button control  
```C#
public class Button: ButtonBase, IElementStyle<Button>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [BaseFocusableControl](https://github.com/Ahatornn/clforms/wiki/BaseFocusableControl) -> [ButtonBase](https://github.com/Ahatornn/clforms/wiki/ButtonBase) -> Button  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<Button\>  

### Constructors
Syntax | Description
--- | --- 
Button() | Initialize a new instance Button
Button(string text) | Initialize a new instance Button  

### Properties
Name | Type | Description
--- | --- | --- 
DialogResult | DialogResult | Gets or sets a value that is returned to the parent form when the button is clicked
Text | string | Gets or sets the text associated with this control
TextAlignment | [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) | Gets or sets the horizontal alignment of the contents of the text  
WordWrap | bool | Indicates whether a multiline text box control automatically wraps words to the beginning of the next line when necessary
DisabledBackground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value to display of background when the control is disabled
DisabledForeground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value to display of text color when the control is disabled
FocusBackground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Focused component background color
FocusForeground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Focused component text color
IsDisabled | bool | Gets or sets a value indicating whether the control cannot respond to user interaction
IsFocus | bool | Gets or sets focus value of component
TabIndex | int | Gets or sets the sequence for moving the TAB key between the controls inside the container
TabStop | bool | Gets or sets a value indicating whether the user can focus on the given control using the TAB key  

### Methods
Syntax | Description
--- | --- 
CanFocus() | Indicates whether component focus can be set
InputAction(ConsoleKeyInfo) | Handles a keystroke
SetFocus() | Sets input focus to current item  

### Events
Event | Description
--- | --- 
OnDialogResultChanged | Occurs when the value of the DialogResult property changes
OnClick | Occurs when the ButtonBase control is clicked
OnTextChanged | Occurs when the value of the Text property changes
OnTextAlignmentChanged | Occurs when the value of the TextAlignment property changes
OnWordWrapChanged | Occurs when the value of the WordWrap property changes
OnDisabledBackgroundChanged | Occurs when the value of the DisabledBackground property changes
OnDisabledChanged | Occurs when the value of the IsDisabled property changes
OnDisabledForegroundChanged | Occurs when the value of the DisabledForeground property changes
OnEnter | Input focus event
OnFocusBackgroundChanged | Occurs when the value of the FocusBackground property changes
OnFocusChanged | Occurs when the value of the IsFocus property changes
OnFocusForegroundChanged | Occurs when the value of the FocusForeground property changes
OnLeave | Input focus loss event
OnTabIndexChanged | Occurs when a property value of TabIndex changes
OnTabStopChanged | Occurs when a property value of TabStop changes