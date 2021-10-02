# DrawUtils.DrawImage Method 
 

Draw a simple image with texture and destination rectangle. This function will stretch the texture to fit the destination rect.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public virtual void DrawImage(
	SpriteBatch spriteBatch,
	Texture2D texture,
	Rectangle destination,
	Color? color = null,
	float scale = 1f,
	Rectangle? sourceRect = null
)
```


#### Parameters
&nbsp;<dl><dt>spriteBatch</dt><dd>Type: SpriteBatch<br />SpriteBatch to draw on.</dd><dt>texture</dt><dd>Type: Texture2D<br />Texture to draw.</dd><dt>destination</dt><dd>Type: Rectangle<br />Destination rectangle.</dd><dt>color (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Color)<br />Optional color tint.</dd><dt>scale (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Optional scale factor.</dd><dt>sourceRect (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Rectangle)<br />Optional source rectangle to use.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_DrawUtils">DrawUtils Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />