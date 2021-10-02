# Entity.UpdateChildren Method 
 

Called every frame to update the children of this entity.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected virtual void UpdateChildren(
	ref Entity targetEntity,
	ref Entity dragTargetEntity,
	ref bool wasEventHandled,
	Point scrollVal
)
```


#### Parameters
&nbsp;<dl><dt>targetEntity</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />The deepest child entity with highest priority that we point on and can be interacted with.</dd><dt>dragTargetEntity</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />The deepest child dragable entity with highest priority that we point on and can be drag if mouse down.</dd><dt>wasEventHandled</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />Set to true if current event was already handled by a deeper child.</dd><dt>scrollVal</dt><dd>Type: Point<br />Combined scrolling value (panels with scrollbar etc) of all parents.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />