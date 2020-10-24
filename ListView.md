### ListView
[ClForms.Elements.ListView](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/ListView.cs)  
Represents a Windows list view control, which displays a collection of items that can be displayed like a table
```C#
public class ListView: ListView<object>, IElementStyle<ListView>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [BaseFocusableControl](https://github.com/Ahatornn/clforms/wiki/BaseFocusableControl) -> [ListView\<T\>](https://github.com/Ahatornn/clforms/wiki/ListViewGeneric) -> ListView  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<ListView\>  
> ListView is derived from ListView\<T\> where T defines the type of item in the list. For a ListView, this type is `object`. You can use ListView\<T\> with the desired type T to get the items immediately in the needed type 