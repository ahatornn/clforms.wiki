Для определения того, где будет располагаться элемент и какими размерами он обладает, существует механизм ядра, следящий за свойством `IsMeasureValid` компонентов. Как только ядром будет обнаружен хотя-бы один элемент со значением этого свойства `false`, запустится механизм переопределения позиционирования и ресайза. Механизм работает в два этапа.  
### Measure
Метод, который по заданному availableSize определяет желаемые размеры и выставляет их в `DesiredSize`. The available space that a parent element can allocate a child element.  
```C#
// Updates the DesiredSize of a Control". Parent elements call this method from their own 
// Measure(Size) implementations to form a recursive layout update
public virtual void Measure(Size availableSize)
```
Суть метода заключается в том. чтобы вызвать `Measure` у всех дочерних элементов с целью определения их желаемого размера. После этого, определить собственный размер, чтобы все дочерние элементы уместились внутри. Для определения области доступной всем дочерним элементам необходимо так же учитывать свойства `Margin` и `Padding` текущего элемента. Так же не забывайте про свойство `AutoSize`, которое в случае значения `false`, в большинстве случаев задаёт `DesiredSize` равным значением параметра `availableSize`.  
Вызывая `Measure` базового класса `Control` задаётся значение для `DesiredSize`, а так же `IsMeasureValid` устанавливается в `true`. Однако свойство `IsVisualValid` задаётся в `false`, т.к. теперь необходимо будет перерисовать компонент.  

### Arrange
Метод указывает контролу его место (x, y) и размеры прямоугольника. Все, что выйдет за эти пределы должно быть обрезано.  
```C#
public virtual void Arrange(Rect finalRect, bool reduceMargin = true)
```
Parameter `finalRect` defines the final size that the parent computes for the child element provided as a [Rect](https://github.com/Ahatornn/clforms/wiki/Rect) instance. Parameter `reduceMargin` indicates if should reduce margin from final rect value.