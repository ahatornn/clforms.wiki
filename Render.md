Для формирования конечного псевдографического интерфейса, библиотека использует несколько этапов. Первое, это подготовка конечного изображения в контексте рисования компонента. Для этих целей используется метод `OnRender`  
```C#
/// Filling a pseudographics drawing context
protected virtual void OnRender(IDrawingContext context)
```
Суть этого метода заключается в том, чтобы воспользоваться объектом [IDrawingContext](https://github.com/Ahatornn/clforms/wiki/IDrawingContext) для описание инструкций рисования. Все графические элементы могут переопределить этот метод по своему усмотрению. Более подробно рассмотрим работу этого метода на примере компонента [ProgressBar](https://github.com/Ahatornn/clforms/wiki/ProgressBar)  
```C#
/// <inheritdoc cref="Control.OnRender"/>
1. protected override void OnRender(IDrawingContext context)
2. {
3.     base.OnRender(context);
4.     var reducedArea = context.ContextBounds.Reduce(Padding);
5.     if (reducedArea.HasEmptyDimension())
6.     {
7.     	return;
8.     }
9.     var leftPart = ((value - minimum) * reducedArea.Width) / (maximum - minimum);
10.    for (var row = 0; row < reducedArea.Height; row++)
11.    {
12.        context.SetCursorPos(Padding.Left, Padding.Top + row);
13.        context.DrawText(new string(' ', leftPart), selectedBackground, selectedForeground);
14.    }
15.    if (showValue)
16.    {
17.        var text = valueAsPerCent
18.		? $"{(value - minimum) * 100 / (maximum - minimum)}%"
19.		: value.ToString();
20.
21.        var leftIndent = (reducedArea.Width - text.Length) / 2;
22.        var topIndent = (reducedArea.Height - 1) / 2;
23.        context.SetCursorPos(Padding.Left + leftIndent, Padding.Top + topIndent);
24.        if (leftIndent < leftPart)
25.        {
26.            context.DrawText(text.Substring(0, Math.Min(leftPart - leftIndent, text.Length)), 
                   selectedBackground, 
                   selectedForeground);
27.            if (leftPart - leftIndent < text.Length)
28.            {
29.                context.DrawText(text.Substring(leftPart - leftIndent), Background, Foreground);
30.            }
31.        }
32.        else
33.        {
34.            context.DrawText(text, Background, Foreground);
35.        }
36.    }
37. }
```  
3: Вызов метода `OnRender` базового класса, который заполняет всю прямоугольную область контекста рисования текущим цветом фона и шрифта компонента.  Вы можете самостоятельно сделать это, используя код, показанный ниже
```C#
context.Release(Background, Foreground, '\0');
```
4: Вычисление прямоугольной области рисования, с учётом заданных отступов.  
5: Если получившееся область слишком мала, то подготовка закончена и метод завершается, т.к. на экране ничего не будет показано.  
9: Вычисляется размер левой части компонента, отображающая текущее значение изменяемой величины.  
10: Цикл, рисующий каждую строку составляющую высоту клиентской части компонента.  
12: Устанавливается курсор в начало прорисовываемой строки.  
13: Формируется строка из пробелов, цвета `selectedForeground` и фоном `selectedBackground` длиной, вычисленной в строке 9.  
15: Проверяется необходимость рисования текста текущего значения изменяемой величины.  
17: Вычисляется отображаемый текст в виде значения или процента.  
21: Рассчитывается отступ слева для печати текста значения изменяемой величины для того чтобы текст был по центру горизонтали.  
22: Рассчитывается отступ сверху для печати текста значения изменяемой величины для того чтобы текст был по центру вертикали.  
23: Устанавливается курсор в начало печати текста значения изменяемой величины.  
24: Вычисляется необходимость печати текста в 2 этапа, если текст пересекает границу фона текущего значения изменяемой величины.  
26: Формируется первая часть строки.  
27: Проверяется необходимость печати второй части текста, если он попал на границу перехода фона.  
29: Формируется вторая часть строки.  
34. Если весь текст умещался без границы перехода фона, формируется текст текущего значения изменяемой величины целиком.  
> Важно помнить, что все инструкции, которые вы задаёте в методе `OnRender` не приводят к мгновенному отображению на экране консольного окна  

В какой момент времени вызывается метод `OnRender`? Если посмотреть на описание [жизненного цикла](https://github.com/Ahatornn/clforms/wiki/How-it-works#life-cycle), то видно, что это происходит при вызове метода `DetectVisualInvalidate()` ядром clforms.  


После того, как для всех компонентов формы будет вызван `OnRender`, будет осуществлён перенос из памяти конечной картинки на консольное окно методом `TransferToScreen()` ядром clforms.