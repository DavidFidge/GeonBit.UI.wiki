# Entity.ToEntitiesDictionary Method 
 

Create and return a dictionary of entities, where key is Identifier and value is the entity. This will include self + all children (and their children), and will only include entities that have Identifier property defined. Note: if multiple entities share the same identifier, the deepest entity in hirarchy will end up in dict.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Dictionary<string, Entity> ToEntitiesDictionary()
```


#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="T_GeonBit_UI_Entities_Entity">Entity</a>)<br />Dictionary with entities by their identifiers.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />