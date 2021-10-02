# MessageBox.MsgBoxOption Constructor 
 

Create the message box option.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public MsgBoxOption(
	string title,
	Func<bool> callback
)
```


#### Parameters
&nbsp;<dl><dt>title</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Text to write on the button.</dd><dt>callback</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.func-1" target="_blank" rel="noopener noreferrer">System.Func</a>(<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>)<br />Action when clicked. Return false if you want to abort and leave the message opened, return true to close it.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_MessageBox_MsgBoxOption">MessageBox.MsgBoxOption Class</a><br /><a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />