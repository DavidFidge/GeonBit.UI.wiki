# TextInput.PrepareInputTextForDisplay Method 
 

Prepare the input paragraph for display.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected string PrepareInputTextForDisplay(
	bool usePlaceholder,
	bool showCaret
)
```


#### Parameters
&nbsp;<dl><dt>usePlaceholder</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, will use the placeholder text. Else, will use the real input text.</dd><dt>showCaret</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, will also add the caret text when needed. If false, will not show caret.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />Processed text that will actually be displayed on screen.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_TextInput">TextInput Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />