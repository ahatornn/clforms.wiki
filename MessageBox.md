### MessageBox
[ClForms.Elements.MessageBox](https://github.com/Ahatornn/clforms/blob/master/ClForms/Elements/MessageBox.cs)  
Displays a message window which presents a message to the user. It is a modal window, blocking other actions in the application until the user closes it. A MessageBox can contain text, buttons, and symbols that inform and instruct the user  
#### Returns
One of the [DialogResult](https://github.com/Ahatornn/clforms/wiki/DialogResult) values

#### Examples
```C#
var messageBoxResult = MessageBox.Show("Some caption", "Some text", 
           MessageBoxIcon.Question, MessageBoxButtons.YesNoCancel);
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

#### Parameters
Name | Description
--- | --- 
caption | The text to display in the title bar of the message box
message | The text to display in the message box
messageIcon | One of the [MessageBoxIcon](https://github.com/Ahatornn/clforms/wiki/MessageBoxIcon) values that specifies which icon to display in the message box
buttons | One of the [MessageBoxButtons](https://github.com/Ahatornn/clforms/wiki/MessageBoxButtons) values that specifies which buttons to display in the message box

#### Methods
```C#
// Displays a message box in front of the specified object and with the specified text.
// It also contains error icon
ShowError(string message)
```
```C#
// Displays a message box in front of the specified object and with the specified caption 
// and text. It also contains error icon
ShowError(string caption, string message)
```
```C#
// Displays a message box in front of the specified object and with the specified caption 
// and exception
ShowError(string caption, Exception exception)
```
```C#
// Displays a message box in front of the specified object and with the specified text
Show(string message)
```
```C#
// Displays a message box in front of the specified object and with the specified caption
// and text
Show(string caption, string message)
```
```C#
// Displays a message box in front of the specified object and with the specified caption,
// text and buttons
Show(string caption, string message, MessageBoxButtons buttons)
```
```C#
// Displays a message box in front of the specified object and with the specified text,
// icon and buttons
Show(string message, MessageBoxIcon messageIcon, MessageBoxButtons buttons)
```
```C#
// Displays a message box in front of the specified object and with the specified caption,
// text, icon and buttons
Show(string caption, string message, MessageBoxIcon messageIcon, MessageBoxButtons buttons)
```