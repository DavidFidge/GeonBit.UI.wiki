# Anchor Enumeration
 

An Anchor is a pre-defined position in parent entity that we use to position a child. For eample, we can use anchors to position an entity at the bottom-center point of its parent. Note: anchor affect both the position relative to parent and also the offset origin point of the entity.

**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public enum Anchor
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.Center">**Center**</td><td>0</td><td>Center of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.TopLeft">**TopLeft**</td><td>1</td><td>Top-Left corner of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.TopRight">**TopRight**</td><td>2</td><td>Top-Right corner of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.TopCenter">**TopCenter**</td><td>3</td><td>Top-Center of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.BottomLeft">**BottomLeft**</td><td>4</td><td>Bottom-Left corner of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.BottomRight">**BottomRight**</td><td>5</td><td>Bottom-Right corner of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.BottomCenter">**BottomCenter**</td><td>6</td><td>Bottom-Center of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.CenterLeft">**CenterLeft**</td><td>7</td><td>Center-Left of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.CenterRight">**CenterRight**</td><td>8</td><td>Center-Right of parent element.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.Auto">**Auto**</td><td>9</td><td>Automatically position this entity below its older sibling.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.AutoInline">**AutoInline**</td><td>10</td><td>Automatically position this entity to the right side of its older sibling, and begin a new row whenever exceeding the parent container width.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.AutoInlineNoBreak">**AutoInlineNoBreak**</td><td>11</td><td>Automatically position this entity to the right side of its older sibling, even if exceeding parent container width.</td></tr><tr><td /><td target="F:GeonBit.UI.Entities.Anchor.AutoCenter">**AutoCenter**</td><td>12</td><td>Position of the older sibling bottom, eg align this entity based on its older sibling, but center on X axis. Use this property to place entities one after another but keep them aligned to center (especially paragraphs).</td></tr></table>

## See Also


#### Reference
<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />