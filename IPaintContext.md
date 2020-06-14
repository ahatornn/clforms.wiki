### IPaintContext
[ClForms.Abstractions.Engine.IPaintContext](https://github.com/Ahatornn/clforms/blob/master/ClForms/Abstractions/Engine/IPaintContext.cs)  
Custom drawing context
```C#
public interface IPaintContext
```

### Methods
Syntax | Description
--- | --- 
SetCursorPos(int x, int y) | Specifies the coordinates of the start of drawing
SetCursorPos([Point](https://github.com/Ahatornn/clforms/wiki/Point) point) | Specifies the coordinates of the start of drawing
DrawText(string text) | Draws text in current coordinates and with current background and font colors
DrawText(char @char) | Draws symbol in current coordinates and with current background and font colors
DrawText(string text, [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Draws text in the current coordinates and with the current background and specified font color
DrawText(char @char, [Color](https://github.com/Ahatornn/clforms/wiki/Color) foregroundColor) | Draws symbol in the current coordinates and with the current background and specified font color
DrawText(char @char, [Color](https://github.com/Ahatornn/clforms/wiki/Color) backgroundColor, [Color](https://github.com/Ahatornn/clforms/wiki/Color) foregroundColor) | Draws a symbol in current coordinates with the specified background and font colors
DrawText(string text, [Color](https://github.com/Ahatornn/clforms/wiki/Color) backgroundColor, [Color](https://github.com/Ahatornn/clforms/wiki/Color) foregroundColor) | Draws a text in current coordinates with the specified background and font colors
GetColorPoint(int col, int row) | Gets a [ContextColorPoint](https://github.com/Ahatornn/clforms/wiki/ContextColorPoint) in point col and row