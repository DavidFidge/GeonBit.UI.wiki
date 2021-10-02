# StyleSheet.GetStyleProperty Method 
 

Return stylesheet property for a given state.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public StyleProperty GetStyleProperty(
	string property,
	EntityState state = EntityState.Default,
	bool fallbackToDefault = true
)
```


#### Parameters
&nbsp;<dl><dt>property</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Property identifier.</dd><dt>state (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_EntityState">GeonBit.UI.Entities.EntityState</a><br />State to get property for (if undefined will fallback to default state).</dd><dt>fallbackToDefault (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true and property not found for given state, will fallback to default state.</dd></dl>

#### Return Value
Type: StyleProperty<br />Style property value for given state or default, or null if undefined.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_StyleSheet">StyleSheet Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />