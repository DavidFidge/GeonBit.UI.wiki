# MessageBox.ShowMsgBox Method (String, String, String, Nullable(Vector2), Entity[], Action)
 

Show a message box with just "OK".

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static MessageBox.MessageBoxHandle ShowMsgBox(
	string header,
	string text,
	string closeButtonTxt = null,
	Vector2? size = null,
	Entity[] extraEntities = null,
	Action onDone = null
)
```


#### Parameters
&nbsp;<dl><dt>header</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Message box title.</dd><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Main text to write on the message box.</dd><dt>closeButtonTxt (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Text for the closing button (if not provided will use default).</dd><dt>size (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Message box size (if not provided will use default).</dd><dt>extraEntities (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a>[]<br />Optional array of entities to add to msg box under the text and above the buttons.</dd><dt>onDone (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_blank" rel="noopener noreferrer">System.Action</a><br />Optional callback to call when this msgbox closes.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Utils_MessageBox_MessageBoxHandle">MessageBox.MessageBoxHandle</a><br />Message box panel.

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_MessageBox">MessageBox Class</a><br /><a href="Overload_GeonBit_UI_Utils_MessageBox_ShowMsgBox">ShowMsgBox Overload</a><br /><a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />