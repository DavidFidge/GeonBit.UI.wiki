# DrawUtils.DrawSurface Method 
 

Draw a tiled texture with frame on destination rectangle. This function will draw repeating frame parts + tile center parts to cover destination rect.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public virtual void DrawSurface(
	SpriteBatch spriteBatch,
	Texture2D texture,
	Rectangle destination,
	Vector2 textureFrameWidth,
	float scale = 1f,
	Color? color = null,
	float frameScale = 1f
)
```


#### Parameters
&nbsp;<dl><dt>spriteBatch</dt><dd>Type: SpriteBatch<br />SpriteBatch to draw on.</dd><dt>texture</dt><dd>Type: Texture2D<br />Texture to draw.</dd><dt>destination</dt><dd>Type: Rectangle<br />Destination rectangle.</dd><dt>textureFrameWidth</dt><dd>Type: Vector2<br />Frame width in percents relative to texture file size. For example, 0.1, 0.1 means the frame takes 10% of the texture file.</dd><dt>scale (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Optional scale factor.</dd><dt>color (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Color)<br />Optional color tint.</dd><dt>frameScale (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Optional scale factor for the frame parts.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_DrawUtils">DrawUtils Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />