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
GridBorderChars([BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) borderChars, char topInner, char rightInner, char bottomInner, char leftInner, char verticalInner, char horizontalInner, char crossInner) | Initialize a new GridBorderChars instance
GridBorderChars(char topLeft, char topMiddle, char topRight, char middleLeft, char middleRight, char bottomLeft, char bottomMiddle, char bottomRight, char topInner, char rightInner, char bottomInner, char leftInner, char verticalInner, char horizontalInner, char crossInner) | Initialize a new GridBorderChars instance

### Properties
Name | Type | Description
--- | --- | --- 
**BottomInner** | char | Returns the inner line from bottom
BottomLeft | char | Returns the bottom left corner character
BottomMiddle | char | Returns the bottom middle character
BottomRight | char | Returns the bottom right corner character
**CrossInner** | char | Returns the cross of inner lines
**HorizontalInner** | char | Returns the horizontal inner line
**LeftInner** | char | Returns the inner line from left
MiddleLeft | char | Returns the middle left character
MiddleRight | char | Returns the middle right character
**RightInner** | char | Returns the inner line from right
**TopInner** | char | Returns the inner line from top
TopLeft | char | Returns the upper left corner character
TopMiddle | char | Returns the upper middle character
TopRight | char | Returns the upper right corner character
**VerticalInner** | char | Returns the vertical inner line