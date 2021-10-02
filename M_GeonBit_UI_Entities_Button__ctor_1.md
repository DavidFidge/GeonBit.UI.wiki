# Button Constructor (String, ButtonSkin, Anchor, Nullable(Vector2), Nullable(Vector2))
 

Create the button.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Button(
	string text,
	ButtonSkin skin = ButtonSkin.Default,
	Anchor anchor = Anchor.Auto,
	Vector2? size = null,
	Vector2? offset = null
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Text for the button label.</dd><dt>skin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_ButtonSkin">GeonBit.UI.Entities.ButtonSkin</a><br />Button skin (texture to use).</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Position anchor.</dd><dt>size (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Button size (if not defined will use default size).</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Button">Button Class</a><br /><a href="Overload_GeonBit_UI_Entities_Button__ctor">Button Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />