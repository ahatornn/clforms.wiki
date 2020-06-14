### IDrawingContext
[ClForms.Abstractions.Engine.IDrawingContext](https://github.com/Ahatornn/clforms/blob/master/ClForms/Abstractions/Engine/IDrawingContext.cs)  
Drawing context  
```C#
public interface IDrawingContext: IPaintContext
```  
### Properties
Name | Type | Description
--- | --- | --- 
Background | [IGraphicsDevice](https://github.com/Ahatornn/clforms/wiki/IGraphicsDevice)\<[Color](https://github.com/Ahatornn/clforms/wiki/Color)\> | Gets IGraphicsDevice{Color} of background
Foreground | [IGraphicsDevice](https://github.com/Ahatornn/clforms/wiki/IGraphicsDevice)\<[Color](https://github.com/Ahatornn/clforms/wiki/Color)\> | Gets IGraphicsDevice{Color} of text color
Chars | [IGraphicsDevice](https://github.com/Ahatornn/clforms/wiki/IGraphicsDevice)\<char\> | Gets IGraphicsDevice{Color} of text
ContextBounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the rectangular drawing context area
ControlId | long | Gets the identifier of the component that represents current drawing context
Parent | IDrawingContext | Gets parent context reference  

### Methods
Syntax | Description
--- | --- 
Release([Color](https://github.com/Ahatornn/clforms/wiki/Color) backgroundColor, [Color](https://github.com/Ahatornn/clforms/wiki/Color) foregroundColor, char @char) | Prepare context for drawing
Release([Color](https://github.com/Ahatornn/clforms/wiki/Color) backgroundColor, [Color](https://github.com/Ahatornn/clforms/wiki/Color) foregroundColor) | Prepare context for drawing
Clone(long controlId) | Creates a shallow copy of the IDrawingContext