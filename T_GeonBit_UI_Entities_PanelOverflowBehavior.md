# PanelOverflowBehavior Enumeration
 

How to treat entities that overflow panel boundaries.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public enum PanelOverflowBehavior
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GeonBit.UI.Entities.PanelOverflowBehavior.Overflow">**Overflow**</td><td>0</td><td>Entity will be rendered as usual outside the panel boundaries.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.PanelOverflowBehavior.Clipped">**Clipped**</td><td>1</td><td>Entities that exceed panel boundaries will be clipped. Note: Requires render targets.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.PanelOverflowBehavior.VerticalScroll">**VerticalScroll**</td><td>2</td><td>Entities that exceed panel on Y axis will create a scrollbar. Exceeding on X axis will be hidden. Note: Requires render targets.</td></tr></table>

## See Also


#### Reference
<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />