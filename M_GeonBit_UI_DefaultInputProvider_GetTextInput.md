# DefaultInputProvider.GetTextInput Method 
 

Get textual input from keyboard. If user enter keys it will push them into string, if delete or backspace will remove chars, etc. This also handles keyboard cooldown, to make it feel like windows-input.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public string GetTextInput(
	string txt,
	int lineWidth,
	ref int pos
)
```


#### Parameters
&nbsp;<dl><dt>txt</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />String to push text input into.</dd><dt>lineWidth</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />How many characters can fit in a line.</dd><dt>pos</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />Position to insert / remove characters. -1 to push at the end of string. After done, will contain actual new caret position.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />String after text input applied on it.

#### Implements
<a href="M_GeonBit_UI_IKeyboardInput_GetTextInput">IKeyboardInput.GetTextInput(String, Int32, Int32)</a><br />

## See Also


#### Reference
<a href="T_GeonBit_UI_DefaultInputProvider">DefaultInputProvider Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />