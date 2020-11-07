### GlyphLabel
[ClForms.Elements.GlyphLabel](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/GlyphLabel.cs)  
Represents a label with specified text of glyph
```C#
public class GlyphLabel: Label, IElementStyle<GlyphLabel>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [Label](https://github.com/Ahatornn/clforms/wiki/Label) -> GlyphLabel  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<GlyphLabel\>  

### Examples
<img src="https://github.com/Ahatornn/clforms/blob/master/Images/example_glyphlabel.png" />  

The following code example creates a GlyphLabel, sets its Glyph and Text properties and adds it to a StatusBar.
```C#
statusBar1.AddContent(new GlyphLabel("[↔↕]", "Move") { GlyphForeground = Color.DarkBlue });
statusBar1.AddContent(new GlyphLabel("[Space]", "Set") { GlyphForeground = Color.DarkBlue });
statusBar1.AddContent(new GlyphLabel("[Del]", "Remove") { GlyphForeground = Color.DarkBlue });
```
You can find more examples of using the GlyphLabel in [this project](https://github.com/Ahatornn/clforms/tree/master/Examples/Maze/MazeEditor)  

### Remarks
As default the `Glyph` property is empty, also `GlyphForeground` property is Color.NotSet.

### Constructors
Syntax | Description
--- | --- 
GlyphLabel() | Initialize a new GlyphLabel instance
GlyphLabel(string text) | Initialize a new GlyphLabel instance with text
GlyphLabel(string glyph, string text) | Initialize a new GlyphLabel instance with glyph and text

### Properties
Name | Type | Description
--- | --- | --- 
AutoSize | bool | Gets or sets a value indicating whether the control is resized in accordance with its contents
Background | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the background of a control
BackgroundIsTransparent | bool | Gets a value indicating whether the Background has `Color.NotSet`
Bounds | [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) | Gets the size and location of the control including its nonclient elements, in points, relative to the parent control
DesiredSize | [Size](https://github.com/Ahatornn/clforms/wiki/Size) | Gets the size that this element computed during the measure pass of the layout process
DrawingContext | [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) | Gets a value of the drawing context
Foreground | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the text of a control
ForegroundIsTransparent | bool | Gets a value indicating whether the Foreground has `Color.NotSet`
Height | int? | Gets or sets the height of the control
Id | long | Gets a value of the control's identifier
IsMeasureValid | bool | Gets a value indicating whether component sizing was performed
IsVisualValid | bool | Gets a value indicating whether the component is being re-rendered
**Glyph** | string | Gets or sets the text of glyph associated with this control
**GlyphForeground** | [Color](https://github.com/Ahatornn/clforms/wiki/Color) | Gets or sets a brush that describes the foreground of a glyph
Location | [Point](https://github.com/Ahatornn/clforms/wiki/Point) | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container
Margin | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets the outer margin of an element
Padding | [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) | Gets or sets a [Thickness](https://github.com/Ahatornn/clforms/wiki/Thickness) value that describes the amount of space between a control and its child element
Parent | [ContentControl](https://github.com/Ahatornn/clforms/wiki/ContentControl) | Gets or sets the parent container of the control
Tag | object | Gets or sets the object that contains data about the control  
Text | string | Gets or sets the text associated with this control
TextAlignment | [TextAlignment](https://github.com/Ahatornn/clforms/wiki/TextAlignment) | Gets or sets the horizontal alignment of the contents of the text
Width | int? | Gets or sets the width of the control
WordWrap | bool | Indicates whether a multiline text box control automatically wraps words to the beginning of the next line when necessary

### Methods
Syntax | Description
--- | --- 
Arrange([Rect](https://github.com/Ahatornn/clforms/wiki/Rect)) | Positions child elements and determines a size for a `Control`. Parent elements call this method from their `Arrange(Rect)` implementation to form a recursive layout update
Clear() | Removes all characters from the Text
InvalidateMeasure() | Invalidates the measurement state (layout) for the element
InvalidateMeasureIfAutoSize() | Invalidates the measurement state (layout) for the element if AutoSize property is true otherwise invalidates the rendering of the element
InvalidateVisual() | Invalidates the rendering of the element, and forces a complete new layout pass. OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) is called after the layout cycle is completed
Measure([Size](https://github.com/Ahatornn/clforms/wiki/Size)) | Updates `DesiredSize` of a `Control`. Parent elements call this method from their own `Measure(Size)` implementations to form a recursive layout update
OnRender([IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext)) | Filling a pseudographics drawing context
ParentWindow() | Gets the form the control is in
SetStyle(Action<Control>) | Defines actions with an element style

### Events
Event | Description
--- | --- 
OnAutoSizeChanged | Occurs when the value of the AutoSize property changes
OnBackgroundChanged | Occurs when the value of the Background property changes
OnForegroundChanged | Occurs when the value of the Foreground property changes
**OnGlyphChanged** | Occurs when the value of the Glyph property changes
**OnGlyphForegroundChanged** | Occurs when the value of the GlyphForeground property changes
OnHeightChanged | Occurs when the value of the Height property changes
OnMarginChanged | Occurs when the value of the Margin property changes
OnPaddingChanged | Occurs when the value of the Padding property changes
OnParentChanged | Occurs when the value of the Parent property changes
OnTagChanged | Occurs when the value of the Tag property changes
OnTextChanged | Occurs when the value of the Text property changes
OnTextAlignmentChanged | Occurs when the value of the TextAlignment property changes
OnWidthChanged | Occurs when the value of the Width property changes
OnWordWrapChanged | Occurs when the value of the WordWrap property changes