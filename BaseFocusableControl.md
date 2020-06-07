### BaseFocusableControl
Specifies the basic functionality common to focusable controls
```C#
public abstract class BaseFocusableControl: Control, IFocusableControl
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> BaseFocusableControl  
Derived [IFocusableControl](https://github.com/Ahatornn/clforms/wiki/IFocusableControl)  

### Constructors
Syntax | Description
--- | --- 
BaseFocusableControl() | Initialize a new instance BaseFocusableControl  

### Properties
Name | Type | Description
--- | --- | --- 
DisabledBackground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value to display of background when the control is disabled
DisabledForeground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a value to display of text color when the control is disabled
FocusBackground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Focused component background color
FocusForeground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Focused component text color
IsDisabled | bool | Gets or sets a value indicating whether the control cannot respond to user interaction
IsFocus | bool | Gets or sets focus value of component
TabIndex | int | Gets or sets the sequence for moving the TAB key between the controls inside the container
TabStop | bool | Gets or sets a value indicating whether the user can focus on the given control using the TAB key