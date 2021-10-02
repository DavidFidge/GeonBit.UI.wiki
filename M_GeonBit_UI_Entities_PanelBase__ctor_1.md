# PanelBase Constructor (Vector2, PanelSkin, Anchor, Nullable(Vector2))
 

Create the panel.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public PanelBase(
	Vector2 size,
	PanelSkin skin = PanelSkin.Default,
	Anchor anchor = Anchor.Center,
	Vector2? offset = null
)
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: Vector2<br />Panel size.</dd><dt>skin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_PanelSkin">GeonBit.UI.Entities.PanelSkin</a><br />Panel skin (texture to use). Use PanelSkin.None for invisible panels.</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Position anchor.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_PanelBase">PanelBase Class</a><br /><a href="Overload_GeonBit_UI_Entities_PanelBase__ctor">PanelBase Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />