# Entity.IsNaturallyInteractable Method 
 

Return true if this entity is naturally interactable, like buttons, lists, etc. Entities that are not naturally interactable are things like paragraph, colored rectangle, icon, etc.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected virtual bool IsNaturallyInteractable()
```


#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />True if entity is naturally interactable.

## Remarks
This function should be overrided and implemented by different entities, and either return constant True or False.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />