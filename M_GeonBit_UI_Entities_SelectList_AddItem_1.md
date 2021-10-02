# SelectList.AddItem Method (String, Int32)
 

Add value to list at a specific index.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public void AddItem(
	string value,
	int index
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Value to add.</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />Index to insert the new item into.</dd></dl>

## Remarks
Values can be duplicated, however, this will cause annoying behavior when trying to delete or select by value (will always pick the first found).

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_SelectList">SelectList Class</a><br /><a href="Overload_GeonBit_UI_Entities_SelectList_AddItem">AddItem Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />