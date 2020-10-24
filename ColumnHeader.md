### ColumnHeader\<T\>
[ClForms.Common.ColumnHeader](https://github.com/Ahatornn/clforms/blob/master/ClForms/Common/ColumnHeader.cs)  
Represents a single column header in a ListView control
```C#
public class ColumnHeader<T>
```

### Constructors
Syntax | Description
--- | --- 
ColumnHeader(string text, Func<T, string> displayMember, int? width, [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) alignment) | Initialize a new instance ColumnHeader  

### Properties
Name | Type | Description
--- | --- | --- 
Alignment | [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) | Gets or sets the horizontal alignment of the content
DisplayMember | Func\<T, string\> | Gets or sets the property to display in control column
Text | string | Gets or sets the text displayed in the column header
Width | int? | Gets or sets the width of the column