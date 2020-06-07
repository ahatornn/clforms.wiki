### ButtonBase
Specifies the basic functionality common to button controls  
```C#
public abstract class ButtonBase: BaseFocusableControl
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [BaseFocusableControl](https://github.com/Ahatornn/clforms/wiki/BaseFocusableControl) -> ButtonBase  

### Constructors
Syntax | Description
--- | --- 
ButtonBase() | Initialize a new instance ButtonBase
ButtonBase(string text) | Initialize a new instance ButtonBase with value of the Text  

### Properties
Name | Type | Description
--- | --- | --- 
Text | string | Gets or sets the text associated with this control
WordWrap | bool | Indicates whether a multiline text box control automatically wraps words to the beginning of the next line when necessary
TextAlignment | [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) | Gets or sets the horizontal alignment of the contents of the text