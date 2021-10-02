# ITextValidator.ValidateText Method 
 

Get the new text input value and return true if valid. This function can either return false to scrap input changes, or change the text and return true.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities_TextValidators">GeonBit.UI.Entities.TextValidators</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public virtual bool ValidateText(
	ref string text,
	string oldText
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />New text input value.</dd><dt>oldText</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Previous text input value.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />If TextInput value is legal.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_TextValidators_ITextValidator">ITextValidator Class</a><br /><a href="N_GeonBit_UI_Entities_TextValidators">GeonBit.UI.Entities.TextValidators Namespace</a><br />