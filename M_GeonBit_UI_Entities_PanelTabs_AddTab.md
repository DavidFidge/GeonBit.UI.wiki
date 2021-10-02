# PanelTabs.AddTab Method 
 

Add a new tab to the panel tabs.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public TabData AddTab(
	string name,
	PanelSkin panelSkin = PanelSkin.None
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Tab name (also what will appear on the panel button).</dd><dt>panelSkin (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_PanelSkin">GeonBit.UI.Entities.PanelSkin</a><br />Panel skin to use for this panel.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_TabData">TabData</a><br />The new tab we created - contains the panel and the button to switch it.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_PanelTabs">PanelTabs Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />