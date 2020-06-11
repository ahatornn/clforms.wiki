### ListBox
Represents a Windows control to display a list of items
```C#
public class ListBox: ListBox<object>, IElementStyle<ListBox>
```
Inheritance [Control](https://github.com/Ahatornn/clforms/wiki/Control) -> [BaseFocusableControl](https://github.com/Ahatornn/clforms/wiki/BaseFocusableControl) -> [ListBoxBase\<T\>](https://github.com/Ahatornn/clforms/wiki/ListBoxBase) -> ListBox  
Derived [IElementStyle](https://github.com/Ahatornn/clforms/wiki/IElementStyle)\<ListBox\>  
> ListBox is derived from ListBox\<T\> where T defines the type of item in the list. For a ListBox, this type is `object`. You can use ListBox\<T\> with the desired type T to get the items immediately in the needed type