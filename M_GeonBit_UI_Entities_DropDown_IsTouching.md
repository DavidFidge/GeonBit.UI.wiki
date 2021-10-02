# DropDown.IsTouching Method 
 

Test if a given point is inside entity's boundaries.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public override bool IsTouching(
	Vector2 point
)
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: Vector2<br />Point to test.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />True if point is in entity's boundaries (destination rectangle)

## Remarks
This function result is affected by the 'UseActualSizeForCollision' flag.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_DropDown">DropDown Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />