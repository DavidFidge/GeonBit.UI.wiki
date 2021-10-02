# RichParagraph.PerCharacterManipulationFunc Delegate
 

A function to add per-character manipulation, used for advanced animations.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public delegate void PerCharacterManipulationFunc(
	RichParagraph paragraph,
	char currChar,
	int index,
	ref Color fillColor,
	ref Color outlineColor,
	ref int outlineWidth,
	ref Vector2 offset,
	ref float scale
)
```


#### Parameters
&nbsp;<dl><dt>paragraph</dt><dd>Type: <a href="T_GeonBit_UI_Entities_RichParagraph">GeonBit.UI.Entities.RichParagraph</a><br />The rich paragraph entity.</dd><dt>currChar</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />Value of current character to manipulate.</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />Character index.</dd><dt>fillColor</dt><dd>Type: Color<br />Output fill color.</dd><dt>outlineColor</dt><dd>Type: Color<br />Output outline color.</dd><dt>outlineWidth</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />Output line width.</dd><dt>offset</dt><dd>Type: Vector2<br />Output position offset from original position.</dd><dt>scale</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">System.Single</a><br />Output character scale.</dd></dl>

## See Also


#### Reference
<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />