# Form Constructor 
 

Create the form from a list of fields data. Note: the returned form will be inside an invisible panel without padding and 100% size. This means that you need to provide a panel of your own to put the form inside.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils_Forms">GeonBit.UI.Utils.Forms</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public Form(
	IEnumerable<FormFieldData> fields,
	Panel parent
)
```


#### Parameters
&nbsp;<dl><dt>fields</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_GeonBit_UI_Utils_Forms_FormFieldData">FormFieldData</a>)<br />Fields to generate form from.</dd><dt>parent</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Panel">GeonBit.UI.Entities.Panel</a><br />Optional panel to contain the result form.</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Utils_Forms_Form">Form Class</a><br /><a href="N_GeonBit_UI_Utils_Forms">GeonBit.UI.Utils.Forms Namespace</a><br />