# MessageBox.ShowMsgBox Method (String, String, MessageBox.MsgBoxOption[], Entity[], Nullable(Vector2), Action, Entity)
 

Show a message box with custom buttons and callbacks.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static MessageBox.MessageBoxHandle ShowMsgBox(
	string header,
	string text,
	MessageBox.MsgBoxOption[] options,
	Entity[] extraEntities = null,
	Vector2? size = null,
	Action onDone = null,
	Entity parent = null
)
```


#### Parameters
&nbsp;<dl><dt>header</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Messagebox header.</dd><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Main text.</dd><dt>options</dt><dd>Type: <a href="T_GeonBit_UI_Utils_MessageBox_MsgBoxOption">GeonBit.UI.Utils.MessageBox.MsgBoxOption</a>[]<br />Msgbox response options.</dd><dt>extraEntities (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a>[]<br />Optional array of entities to add to msg box under the text and above the buttons.</dd><dt>size (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Alternative size to use.</dd><dt>onDone (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_blank" rel="noopener noreferrer">System.Action</a><br />Optional callback to call when this msgbox closes.</dd><dt>parent (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />Parent to add message box to (if not defined will use root)</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Utils_MessageBox_MessageBoxHandle">MessageBox.MessageBoxHandle</a><br />Message box handle.

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_MessageBox">MessageBox Class</a><br /><a href="Overload_GeonBit_UI_Utils_MessageBox_ShowMsgBox">ShowMsgBox Overload</a><br /><a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />