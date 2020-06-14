### GridBorderChars
[ClForms.Common.GridBorderChars](https://github.com/Ahatornn/clforms/blob/master/ClForms/Common/GridBorderChars.cs)  
Defines border characters of table
```C#
public class GridBorderChars: BorderChars
```
Inheritance [BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) -> GridBorderChars  

### Constructors
Syntax | Description
--- | --- 
GridBorderChars([BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) borderChars, char middleCenter, char vertLine, char horzLine) | Initialize a new GridBorderChars instance
GridBorderChars(char topLeft, char topMiddle, char topRight, char middleLeft, char middleCenter, char middleRight, char bottomLeft, char bottomMiddle, char bottomRight, char vertLine, char horzLine) | Initialize a new GridBorderChars instance

### Properties
Name | Type | Description
--- | --- | --- 
TopLeft | char | Returns the upper left corner character
TopMiddle | char | Returns the upper middle character
TopRight | char | Returns the upper right corner character
MiddleLeft | char | Returns the middle left character
**MiddleCenter** | char | Returns the intersection character
MiddleRight | char | Returns the middle right character
BottomLeft | char | Returns the bottom left corner character
BottomMiddle | char | Returns the bottom middle character
BottomRight | char | Returns the bottom right corner character
**HorizontalLine** | char | Returns the character of horizontal lines
**VerticalLine** | char | Returns the character of vertical lines
