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

### Events
Event | Description
--- | --- 
OnDialogResultChanged | Occurs when the value of the DialogResult property changes