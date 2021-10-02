# Button.SetCustomSkin Method 
 

Override the default theme textures and set a custom skin for this specific button.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public void SetCustomSkin(
	Texture2D defaultTexture,
	Texture2D mouseHoverTexture,
	Texture2D mouseDownTexture,
	Vector2? frameWidth = null
)
```


#### Parameters
&nbsp;<dl><dt>defaultTexture</dt><dd>Type: Texture2D<br />Texture to use for default state.</dd><dt>mouseHoverTexture</dt><dd>Type: Texture2D<br />Texture to use when mouse hover over the button.</dd><dt>mouseDownTexture</dt><dd>Type: Texture2D<br />Texture to use when mouse button is down over this button.</dd><dt>frameWidth (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Vector2)<br />The width of the custom texture's frame, in percents of texture size.</dd></dl>

## Remarks
You must provide all state textures when overriding button skin.

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_Button">Button Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />