# DropDown.Priority Property 
 

Set entity render and update priority. DropDown entity override this function to give some bonus priority, since when list is opened it needs to override entities under it, which usually have bigger index in container.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected override int Priority { get; }
```


#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_DropDown">DropDown Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />