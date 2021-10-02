# TexturesGetter(*TEnum*).Item Property (*TEnum*, EntityState)
 

Get texture for enum state and entity state. This is for textures that don't have different states, like mouse hover, down, or default.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Texture2D this[
	TEnum i,
	EntityState s
] { get; set; }
```


#### Parameters
&nbsp;<dl><dt>i</dt><dd>Type: <a href="T_GeonBit_UI_TexturesGetter_1">*TEnum*</a><br />Texture enum identifier.</dd><dt>s</dt><dd>Type: <a href="T_GeonBit_UI_Entities_EntityState">GeonBit.UI.Entities.EntityState</a><br />Entity state to get texture for.</dd></dl>

#### Return Value
Type: Texture2D<br />Loaded texture.

## See Also


#### Reference
<a href="T_GeonBit_UI_TexturesGetter_1">TexturesGetter(TEnum) Class</a><br /><a href="Overload_GeonBit_UI_TexturesGetter_1_Item">Item Overload</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />