# VerticalScrollbar Constructor (UInt32, UInt32, Anchor, Nullable(Vector2), Boolean)
 

Create the scrollbar.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public VerticalScrollbar(
	uint min,
	uint max,
	Anchor anchor = Anchor.Auto,
	Vector2? offset = null,
	bool adjustMaxAutomatically = false
)
```


#### Parameters
&nbsp;<dl><dt>min</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">System.UInt32</a><br />Min scrollbar value.</dd><dt>max</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">System.UInt32</a><br />Max scrollbar value.</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Position anchor.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd><dt>adjustMaxAutomatically (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />If true, the scrollbar will set its max value automatically based on entities in its parent.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_VerticalScrollbar">VerticalScrollbar Class</a><br /><a href="Overload_GeonBit_UI_Entities_VerticalScrollbar__ctor">VerticalScrollbar Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />