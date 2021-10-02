# Entity.Find(*T*) Method (String, Boolean)
 

Find and return first occurance of a child entity with a given identifier and specific type.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public T Find<T>(
	string identifier,
	bool recursive = false
)
where T : Entity

```


#### Parameters
&nbsp;<dl><dt>identifier</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />Identifier to find.</dd><dt>recursive (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, will search recursively in children of children. If false, will search only in direct children.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Entity type to get.</dd></dl>

#### Return Value
Type: *T*<br />First found entity with given identifier and type, or null if nothing found.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="Overload_GeonBit_UI_Entities_Entity_Find">Find Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />