# SelectList.OnCreatedListParagraph Method 
 

Called for every new paragraph entity created as part of the list, to allow children classes to add extra processing etc to list labels.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected virtual void OnCreatedListParagraph(
	Paragraph paragraph
)
```


#### Parameters
&nbsp;<dl><dt>paragraph</dt><dd>Type: <a href="T_GeonBit_UI_Entities_Paragraph">GeonBit.UI.Entities.Paragraph</a><br />The newly created paragraph once ready (after added to list container).</dd></dl>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_SelectList">SelectList Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />