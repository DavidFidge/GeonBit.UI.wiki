# Entity.CalcActualSizeInPixels Method 
 

Takes a size value in vector, that can be in percents or units, and convert it to absolute size in pixels. For example, if given size is 0.5f this will calculate it to be half its parent size, as it should be.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected virtual Point CalcActualSizeInPixels(
	Vector2 size
)
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: Vector2<br />Size to calculate.</dd></dl>

#### Return Value
Type: Point<br />Actual size in pixels.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Entity">Entity Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />