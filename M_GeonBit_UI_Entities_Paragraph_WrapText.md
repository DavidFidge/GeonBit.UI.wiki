# Paragraph.WrapText Method 
 

Wrap text to fit destination rect. Most if this code is coming from: http://stackoverflow.com/questions/15986473/how-do-i-implement-word-wrap

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public string WrapText(
	SpriteFont font,
	string text,
	float maxLineWidth,
	float fontSize
)
```


#### Parameters
&nbsp;<dl><dt>font</dt><dd>Type: SpriteFont<br />Font of the text to wrap.</dd><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Text content.</dd><dt>maxLineWidth</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Max line width to wrap.</dd><dt>fontSize</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Font scale (scale you are about to use when drawing the text).</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />Text that is wrapped to fit the given length (by adding line breaks at the right places).

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Paragraph">Paragraph Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />