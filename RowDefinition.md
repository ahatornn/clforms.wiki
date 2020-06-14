### RowDefinition
[ClForms.Common.Grid.RowDefinition](https://github.com/Ahatornn/clforms/blob/master/ClForms/Common/Grid/RowDefinition.cs)  
Defines row-specific properties that apply to Grid elements
```C#
public class RowDefinition: GridLayoutDefinition
```
Inheritance [GridLayoutDefinition](https://github.com/Ahatornn/clforms/wiki/GridLayoutDefinition) -> RowDefinition

### Constructors
Syntax | Description
--- | --- 
RowDefinition() | Initialize a new RowDefinition instance
RowDefinition([SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) sizeType) | Initialize a new RowDefinition instance with [SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType)
RowDefinition([SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) sizeType, int width) | Initialize a new RowDefinition instance with [SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) and width value

### Properties
Name | Type | Description
--- | --- | --- 
**Height** | int | Gets or sets the height value of the row
SizeType | [SizeType](https://github.com/Ahatornn/clforms/wiki/SizeType) | Gets or sets a value indicating how to resize rows or columns relative to the table containing it