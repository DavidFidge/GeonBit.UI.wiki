# DefaultInputProvider.TransformMousePosition Method 
 

Calculate and return current cursor position transformed by a matrix.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Vector2 TransformMousePosition(
	Matrix? transform
)
```


#### Parameters
&nbsp;<dl><dt>transform</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(Matrix)<br />Matrix to transform cursor position by.</dd></dl>

#### Return Value
Type: Vector2<br />Cursor position with optional transform applied.

#### Implements
<a href="M_GeonBit_UI_IMouseInput_TransformMousePosition">IMouseInput.TransformMousePosition(Nullable(Matrix))</a><br />

## See Also


#### Reference
<a href="T_GeonBit_UI_DefaultInputProvider">DefaultInputProvider Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />