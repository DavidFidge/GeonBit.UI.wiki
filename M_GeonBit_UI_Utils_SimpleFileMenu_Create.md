# SimpleFileMenu.Create Method 
 

Create the file menu and return the root panel. The result would be a panel containing a group of dropdown entities, which implement the file menu layout. The id of every dropdown is "menu-[menu-title]". Note: the returned file menu panel comes without parent, you need to add it to your UI tree manually.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static Panel Create(
	SimpleFileMenu.MenuLayout layout,
	PanelSkin skin = PanelSkin.Simple
)
```


#### Parameters
&nbsp;<dl><dt>layout</dt><dd>Type: <a href="T_GeonBit_UI_Utils_SimpleFileMenu_MenuLayout">GeonBit.UI.Utils.SimpleFileMenu.MenuLayout</a><br />Layout to create file menu for.</dd><dt>skin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_PanelSkin">GeonBit.UI.Entities.PanelSkin</a><br />Skin to use for panels and dropdown of this file menu.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_Panel">Panel</a><br />Menu root panel.

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_SimpleFileMenu">SimpleFileMenu Class</a><br /><a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />