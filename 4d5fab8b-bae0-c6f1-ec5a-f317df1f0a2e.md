# DefaultInputProvider.TransformMousePosition Method 
 

Calculate and return current cursor position transformed by a matrix.

**Namespace:**&nbsp;<a href="82b9fe24-728b-5a15-8d13-34b6eb3b0c5b">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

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
<a href="0a6784a1-7177-1d05-cb14-e36d2fd3f644">IMouseInput.TransformMousePosition(Nullable(Matrix))</a><br />

## See Also


#### Reference
<a href="5e42db83-8419-0e7e-2641-b0ec118cd49e">DefaultInputProvider Class</a><br /><a href="82b9fe24-728b-5a15-8d13-34b6eb3b0c5b">GeonBit.UI Namespace</a><br />