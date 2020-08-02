### GridSpanBorderChars
[ClForms.Common.GridSpanBorderChars](https://github.com/Ahatornn/clforms/blob/master/ClForms/Common/GridSpanBorderChars.cs)  
Defines border characters of table with spanned cells
```C#
public class GridSpanBorderChars: GridBorderChars
```
Inheritance [BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) -> [GridBorderChars](https://github.com/Ahatornn/clforms/wiki/GridBorderChars) -> GridSpanBorderChars

### Constructors
Syntax | Description
--- | ---
 GridSpanBorderChars([BorderChars](https://github.com/Ahatornn/clforms/wiki/BorderChars) borderChars, char topInner, char rightInner, char bottomInner, char leftInner, char verticalInner, char horizontalInner, char crossInner, char crossSpanTopInner, char crossSpanRightInner, char crossSpanBottomInner, char crossSpanLeftInner, char crossSpanCornerTopInner, char crossSpanCornerRightInner, char crossSpanCornerBottomInner, char crossSpanCornerLeftInner) | Initialize a new GridSpanBorderChars instance
GridSpanBorderChars(char topLeft, char topMiddle, char topRight, char middleLeft, char middleRight, char bottomLeft, char bottomMiddle, char bottomRight, char topInner, char rightInner, char bottomInner, char leftInner, char verticalInner, char horizontalInner, char crossInner, char crossSpanTopInner, char crossSpanRightInner, char crossSpanBottomInner, char crossSpanLeftInner, char crossSpanCornerTopInner, char crossSpanCornerRightInner, char crossSpanCornerBottomInner, char crossSpanCornerLeftInner) | Initialize a new GridSpanBorderChars instance

### Properties

x | a | b | c | d | e | f | j | h | i | j | k | l | m
--- |--- | --- |--- | --- |--- |--- |--- |--- |--- |--- |--- |--- |---
1 | ╔ | ═ | ╤ | ═ | ═ | ═ | ╤ | ═ | ═ | ═ | ╤ | ═ | ╗
2 | ║ |   | │ |   |   |   | │ |   |   |   | │ |   | ║
3 | ╟ | ─ | ┼ | ─ | ─ | ─ | ┴ | ─ | ─ | ─ | ┼ | ─ | ╢
4 | ║ |   | │ |   |   |   |   |   |   |   | │ |   | ║
5 | ║ |   | │ |   | ┌ | ─ | ┬ | ─ | ┐ |   | │ |   | ║
6 | ║ |   | │ |   | │ |   | │ |   | │ |   | │ |   | ║
7 | ╟ | ─ | ┤ |   | ├ |   | ┼ |   | ┤ |   | ├ | ─ | ╢
8 | ║ |   | │ |   | │ |   | │ |   | │ |   | │ |   | ║
9 | ║ |   | │ |   | └ | ─ | ┴ | ─ | ┘ |   | │ |   | ║
10 | ║ |   | │ |   |   |   |   |   |   |   | │ |   | ║
11 | ╟ | ─ | ┼ | ─ | ─ | ─ | ┬ | ─ | ─ | ─ | ┼ | ─ | ╢
12 | ║ |   | │ |   |   |   | │ |   |   |   | │ |   | ║
13 | ╚ | ═ | ╧ | ═ | ═ | ═ | ╧ | ═ | ═ | ═ | ╧ | ═ | ╝

Name | Type | Description | Example cell
--- | --- | --- | ---
BottomInner | char | Returns the inner line from bottom | 
BottomLeft | char | Returns the bottom left corner character | 
BottomMiddle | char | Returns the bottom middle character | 
BottomRight | char | Returns the bottom right corner character | 
CrossInner | char | Returns the cross of inner lines | 
**CrossSpanBottomInner** | char | Returns the inner line with bottom spanned | 
**CrossSpanCornerBottomInner** | char | Returns the inner line of right-bottom spanned corner | 
**CrossSpanCornerLeftInner** | char | Returns the inner line of left-bottom spanned corner | 
**CrossSpanCornerRightInner** | char | Returns the inner line of right-top spanned corner | 
**CrossSpanCornerTopInner** | char | Returns the inner line of left-top spanned corner | 
**CrossSpanLeftInner** | char | Returns the inner line with left spanned | 
**CrossSpanRightInner** | char | Returns the inner line with right spanned | 
**CrossSpanTopInner** | char | Returns the inner line with top spanned | 
HorizontalInner | char | Returns the horizontal inner line | 
LeftInner | char | Returns the inner line from left | 
MiddleLeft | char | Returns the middle left character | 
MiddleRight | char | Returns the middle right character | 
RightInner | char | Returns the inner line from right | 
TopInner | char | Returns the inner line from top | 
TopLeft | char | Returns the upper left corner character | 
TopMiddle | char | Returns the upper middle character | 
TopRight | char | Returns the upper right corner character | 
VerticalInner | char | Returns the vertical inner line | 