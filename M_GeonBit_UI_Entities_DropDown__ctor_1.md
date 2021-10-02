# DropDown Constructor (Vector2, Anchor, Nullable(Vector2), PanelSkin, Nullable(PanelSkin), Boolean)
 

Create the DropDown list.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public DropDown(
	Vector2 size,
	Anchor anchor = Anchor.Auto,
	Vector2? offset = null,
	PanelSkin skin = PanelSkin.ListBackground,
	PanelSkin? listSkin = null,
	bool showArrow = true
)
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: Vector2<br />List size (refers to the whole size of the list + the header when dropdown list is opened).</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Position anchor.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd><dt>skin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_PanelSkin">GeonBit.UI.Entities.PanelSkin</a><br />Panel skin to use for this DropDown list and header.</dd><dt>listSkin (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(<a href="T_GeonBit_UI_Entities_PanelSkin">PanelSkin</a>)<br />An optional skin to use for the dropdown list only (if you want a different skin for the list).</dd><dt>showArrow (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, will show an up/down arrow next to the dropdown text.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_DropDown">DropDown Class</a><br /><a href="Overload_GeonBit_UI_Entities_DropDown__ctor">DropDown Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />