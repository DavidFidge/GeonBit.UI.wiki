# RichParagraph Constructor (String, Anchor, Nullable(Vector2), Nullable(Vector2), Nullable(Single))
 

Create the paragraph.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public RichParagraph(
	string text,
	Anchor anchor = Anchor.Auto,
	Vector2? size = null,
	Vector2? offset = null,
	float? scale = null
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Paragraph text (accept new line characters).</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Position anchor.</dd><dt>size (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Paragraph size (note: not font size, but the region that will contain the paragraph).</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd><dt>scale (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>)<br />Optional font size.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_RichParagraph">RichParagraph Class</a><br /><a href="Overload_GeonBit_UI_Entities_RichParagraph__ctor">RichParagraph Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />