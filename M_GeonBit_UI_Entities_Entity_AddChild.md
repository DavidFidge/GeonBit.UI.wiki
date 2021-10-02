# Entity.AddChild Method 
 

Add a child entity.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Entity AddChild(
	Entity child,
	bool inheritParentState = false,
	int index = -1
)
```


#### Parameters
&nbsp;<dl><dt>child</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />Entity to add as child.</dd><dt>inheritParentState (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, this entity will inherit the parent's state (set InheritParentState property).</dd><dt>index (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />If provided, will be the index in the children array to push the new entity.</dd></dl>

#### Return Value
Type: <a href="T_GeonBit_UI_Entities_Entity">Entity</a><br />The newly added entity.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />