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
Checked | bool | Gets or set a value indicating whether the CheckBox is in the checked state
CheckState | CheckState | Gets or sets the state of the CheckBox
ThreeState | bool | Gets or sets a value indicating whether the CheckBox will allow three check states rather than two