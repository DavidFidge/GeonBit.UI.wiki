# Entity.SetStyleProperty Method 
 

Set a stylesheet property.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public void SetStyleProperty(
	string property,
	StyleProperty value,
	EntityState state = EntityState.Default,
	bool markAsDirty = true
)
```


#### Parameters
&nbsp;<dl><dt>property</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Property identifier.</dd><dt>value</dt><dd>Type: StyleProperty<br />Property value.</dd><dt>state (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_EntityState">GeonBit.UI.Entities.EntityState</a><br />State to set property for.</dd><dt>markAsDirty (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, will mark this entity as dirty after this style change.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />