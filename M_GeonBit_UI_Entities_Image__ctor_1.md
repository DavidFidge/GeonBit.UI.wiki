# Image Constructor (Texture2D, Nullable(Vector2), ImageDrawMode, Anchor, Nullable(Vector2))
 

Create the new image entity.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Image(
	Texture2D texture,
	Vector2? size = null,
	ImageDrawMode drawMode = ImageDrawMode.Stretch,
	Anchor anchor = Anchor.Auto,
	Vector2? offset = null
)
```


#### Parameters
&nbsp;<dl><dt>texture</dt><dd>Type: Texture2D<br />Image texture.</dd><dt>size (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Image size.</dd><dt>drawMode (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_ImageDrawMode">GeonBit.UI.Entities.ImageDrawMode</a><br />How to draw the image (see ImageDrawMode for more info).</dd><dt>anchor (Optional)</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Anchor">GeonBit.UI.Entities.Anchor</a><br />Poisition anchor.</dd><dt>offset (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />Offset from anchor position.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Image">Image Class</a><br /><a href="Overload_GeonBit_UI_Entities_Image__ctor">Image Overload</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />