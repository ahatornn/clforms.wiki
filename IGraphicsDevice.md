### IGraphicsDevice
[ClForms.Abstractions.Engine.IGraphicsDevice](https://github.com/Ahatornn/clforms/blob/master/ClForms/Abstractions/Engine/IGraphicsDevice.cs)  
Defines the value of T at a drawing context point  
```C#
public interface IGraphicsDevice<out T>
```   
### Properties
Name | Type | Description
--- | --- | --- 
this[int colIndex, int rowIndex] | T | Defines a value at a point based on the coordinates
this[[Point](https://github.com/Ahatornn/clforms/wiki/Point) point] | T | Defines a value at a point based on the [Point](https://github.com/Ahatornn/clforms/wiki/Point)