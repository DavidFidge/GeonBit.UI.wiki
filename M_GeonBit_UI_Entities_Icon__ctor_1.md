# Icon Constructor (IconType, Anchor, Single, Boolean, Nullable(Vector2))
 

Create a new icon. Note: if you want to use your own texture for the icon, simply set 'icon' to be IconType.None and replace 'Texture' with your own texture after it is created.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Icon(
	IconType icon,
	Anchor anchor = Anchor.Auto,
	float scale = 1f,
	bool background = false,
	Vector2? offset = null
)
```


#### Parameters
&nbsp;<dl><dt>icon</dt><dd>Type: <a href="T_GeonBit_UI_Entities_IconType">GeonBit.UI.Entities.IconType</a><br />A pre-defined icon to draw.</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Position anchor.</dd><dt>scale (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Icon default scale.</dd><dt>background (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />Whether or not to show icon inventory-like background.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Icon">Icon Class</a><br /><a href="Overload_GeonBit_UI_Entities_Icon__ctor">Icon Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />