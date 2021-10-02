# UserInterface.SetCursor Method (Texture2D, Int32, Nullable(Point))
 

Set cursor graphics from a custom texture.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public void SetCursor(
	Texture2D texture,
	int drawWidth = 32,
	Point? offset = null
)
```


#### Parameters
&nbsp;<dl><dt>texture</dt><dd>Type: Texture2D<br />Texture to use for cursor.</dd><dt>drawWidth (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />Width, in pixels to draw the cursor. Height will be calculated automatically to fit texture propotions.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Point)<br />Cursor offset from mouse position (if not provided will draw cursor with top-left corner on mouse position).</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_UserInterface">UserInterface Class</a><br /><a href="Overload_GeonBit_UI_UserInterface_SetCursor">SetCursor Overload</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />