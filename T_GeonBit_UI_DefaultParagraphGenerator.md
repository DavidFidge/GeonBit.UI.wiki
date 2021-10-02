# DefaultParagraphGenerator Delegate
 

Callback to generate default paragraph type for internal entities.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public delegate Paragraph DefaultParagraphGenerator(
	string text,
	Anchor anchor,
	Color? color = null,
	float? scale = null,
	Vector2? size = null,
	Vector2? offset = null
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Paragraph starting text.</dd><dt>anchor</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Paragraph anchor.</dd><dt>color (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Color)<br />Optional fill color.</dd><dt>scale (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>)<br />Optional scale.</dd><dt>size (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Optional size.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Optional offset</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_Paragraph">Paragraph</a><br />

## See Also


#### Reference
<a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />