# Entity.GetPreviousEntity Method 
 

Return the entity before this one in parent container, aka the next older sibling.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected Entity GetPreviousEntity(
	bool skipInvisibles = false
)
```


#### Parameters
&nbsp;<dl><dt>skipInvisibles (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, will skip invisible entities, eg will return the first visible older sibling.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_Entity">Entity</a><br />Entity before this in parent, or null if first in parent or if orphan entity.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />