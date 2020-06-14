### ColumnDefinition
[ClForms.Common.Grid.ColumnDefinition](https://github.com/Ahatornn/clforms/blob/master/ClForms/Common/Grid/ColumnDefinition.cs)  
Defines column-specific properties that apply to Grid elements
```C#
public class ColumnDefinition: GridLayoutDefinition
```
Inheritance [GridLayoutDefinition](https://github.com/Ahatornn/clforms/wiki/GridLayoutDefinition) -> ColumnDefinition

### Constructors
Syntax | Description
--- | --- 
ColumnDefinition() | Initialize a new ColumnDefinition instance
ColumnDefinition([SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) sizeType) | Initialize a new ColumnDefinition instance with [SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType)
ColumnDefinition([SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) sizeType, int width) | Initialize a new ColumnDefinition instance with [SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) and width value

### Properties
Name | Type | Description
--- | --- | --- 
SizeType | [SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) | Gets or sets a value indicating how to resize rows or columns relative to the table containing it
**Width** | int | Gets or sets the width value of the column