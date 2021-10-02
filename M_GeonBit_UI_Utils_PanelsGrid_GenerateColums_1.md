# PanelsGrid.GenerateColums Method (Int32, Entity, Nullable(Vector2), PanelSkin)
 

Generate and return a set of panels aligned next to each other with a constant size. This is useful for cases like when you want to divide your panel into 3 colums.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static Panel[] GenerateColums(
	int amount,
	Entity parent,
	Vector2? columnSize = null,
	PanelSkin skin = PanelSkin.None
)
```


#### Parameters
&nbsp;<dl><dt>amount</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />How many panels to create.</dd><dt>parent</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />Optional parent entity to add panels to.</dd><dt>columnSize (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Size of every column. If not set will be 1f / amount with auto-set height.</dd><dt>skin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_PanelSkin">GeonBit.UI.Entities.PanelSkin</a><br />Panels skin to use (default to None, making them invisible.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_Panel">Panel</a>[]<br />Array with generated panels.

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_PanelsGrid">PanelsGrid Class</a><br /><a href="Overload_GeonBit_UI_Utils_PanelsGrid_GenerateColums">GenerateColums Overload</a><br /><a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />