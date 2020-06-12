### MessageBox
Displays a message window which presents a message to the user. It is a modal window, blocking other actions in the application until the user closes it. A MessageBox can contain text, buttons, and symbols that inform and instruct the user  
#### Returns
One of the [DialogResult](https://github.com/Ahatornn/clforms/wiki/DialogResult) values

#### Examples
```C#
var messageBoxResult = MessageBox.Show("Some caption", "Some text", MessageBoxIcon.Question, MessageBoxButtons.YesNoCancel);
if (messageBoxResult == DialogResult.Cancel)
{
    // action
}
if (messageBoxResult == DialogResult.No)
{
    // action
}
if (messageBoxResult == DialogResult.Yes)
{
    // action
}
```

#### Methods
```C#
ShowError(string message)
```
Displays a message box in front of the specified object and with the specified text. It also contains error icon
