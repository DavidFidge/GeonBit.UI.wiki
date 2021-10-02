# PanelsGrid.GenerateColums Method (Vector2[], Entity, PanelSkin)
 

Generate and return a set of panels aligned next to each other. This is useful for cases like when you want to divide your panel into 3 colums.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static Panel[] GenerateColums(
	Vector2[] panelSizes,
	Entity parent,
	PanelSkin skin = PanelSkin.None
)
```


#### Parameters
&nbsp;<dl><dt>panelSizes</dt><dd>Type: Vector2[]<br />Array with panel sizes to generate (also determine how many panels to return).</dd><dt>parent</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />Optional parent entity to add panels to.</dd><dt>skin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_PanelSkin">GeonBit.UI.Entities.PanelSkin</a><br />Panels skin to use (default to None, making them invisible.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_Panel">Panel</a>[]<br />Array with generated panels.

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_PanelsGrid">PanelsGrid Class</a><br /><a href="Overload_GeonBit_UI_Utils_PanelsGrid_GenerateColums">GenerateColums Overload</a><br /><a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />