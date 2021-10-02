# SelectList Class
 

List of items (strings) user can scroll and pick from.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_GeonBit_UI_Entities_Entity">GeonBit.UI.Entities.Entity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GeonBit_UI_Entities_PanelBase">GeonBit.UI.Entities.PanelBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GeonBit.UI.Entities.SelectList<br />
**Namespace:**&nbsp;<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class SelectList : PanelBase
```

The SelectList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList__ctor">SelectList()</a></td><td>
Create emprt select list with default params.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList__ctor_1">SelectList(Anchor, Nullable(Vector2))</a></td><td>
Create the select list with default values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList__ctor_2">SelectList(Vector2, Anchor, Nullable(Vector2), PanelSkin)</a></td><td>
Create the select list.</td></tr></table>&nbsp;
<a href="#selectlist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity__scaledOffset">_scaledOffset</a></td><td>
Get offset with current UI scale applied.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity__scaledPadding">_scaledPadding</a></td><td>
Get offset with current UI scale applied.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity__scaledSize">_scaledSize</a></td><td>
Get size with current UI scale applied. Note: doesn't effect relative sizes with values from 0.0 to 1.0.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity__scaledSpaceAfter">_scaledSpaceAfter</a></td><td>
Get extra space after with current UI scale applied.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity__scaledSpaceBefore">_scaledSpaceBefore</a></td><td>
Get extra space before with current UI scale applied.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Anchor">Anchor</a></td><td>
Set / get anchor.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Background">Background</a></td><td>
Optional background entity that will not respond to events and will always be rendered right behind this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Children">Children</a></td><td>
Get / set children list.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_Count">Count</a></td><td>
How many items currently in the list.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_DebugDraw">DebugDraw</a></td><td>
If true, will add debug drawing to UI system to show offsets, margin, etc.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Draggable">Draggable</a></td><td>
Is the entity draggable (eg can a user grab it and drag it around).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_Empty">Empty</a></td><td>
Is the list currently empty.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_EntityDefaultSize">EntityDefaultSize</a></td><td>
Return the default size for this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_FillColor">FillColor</a></td><td>
Entity fill color - this is just a sugarcoat to access the default fill color style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_GlobalScale">GlobalScale</a></td><td>
Get the active user interface global scale.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_HasSelectedValue">HasSelectedValue</a></td><td>
Return if currently have a selected value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_InternalDestRect">InternalDestRect</a></td><td>
Get internal destination rect.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_IsDirty">IsDirty</a></td><td>
Get if this entity needs to recalculate destination rect.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_IsFocused">IsFocused</a></td><td>
Does this entity or one of its children currently focused?
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_IsMouseDown">IsMouseDown</a></td><td>
Return if the mouse is currently pressing on this entity (eg over it and left mouse button is down).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_IsMouseOver">IsMouseOver</a></td><td>
Return if the mouse is currently over this entity (regardless of whether or not mouse button is down).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_Items">Items</a></td><td>
Get / set all items.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_KeyboardInput">KeyboardInput</a></td><td>
Get keyboard input provider.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_MaxSize">MaxSize</a></td><td>
If defined, will limit the maximum size of this entity when calculating size. This is especially useful for entities with size that depends on their parent entity size, for example if you define an entity to take 20% of its parent space but can't be more than 200 pixels width.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_MinSize">MinSize</a></td><td>
If defined, will limit the minimum size of this entity when calculating size. This is especially useful for entities with size that depends on their parent entity size, for example if you define an entity to take 20% of its parent space but can't be less than 200 pixels width.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_MouseInput">MouseInput</a></td><td>
Get mouse input provider.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Offset">Offset</a></td><td>
Set / get offset.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Opacity">Opacity</a></td><td>
Entity fill color opacity - this is just a sugarcoat to access the default fill color alpha style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_OutlineColor">OutlineColor</a></td><td>
Entity outline color - this is just a sugarcoat to access the default outline color style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_OutlineOpacity">OutlineOpacity</a></td><td>
Entity outline color opacity - this is just a sugarcoat to access the default outline color alpha style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_OutlineWidth">OutlineWidth</a></td><td>
Entity outline width - this is just a sugarcoat to access the default outline color style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_OverflowScrollVal">OverflowScrollVal</a></td><td>
Get overflow scrollbar value.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Padding">Padding</a></td><td>
Entity padding - this is just a sugarcoat to access the default padding style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Parent">Parent</a></td><td>
Get the direct parent of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Priority">Priority</a></td><td>
Return entity priority in drawing order and event handling.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_RawStyleSheet">RawStyleSheet</a></td><td>
Get / set raw stylesheet.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Scale">Scale</a></td><td>
Entity scale - this is just a sugarcoat to access the default scale style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_ScrollPosition">ScrollPosition</a></td><td>
Current scrollbar position.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_SelectedIndex">SelectedIndex</a></td><td>
Currently selected item index (or -1 if none is selected).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_SelectList_SelectedValue">SelectedValue</a></td><td>
Currently selected item value (or null if none is selected).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_ShadowColor">ShadowColor</a></td><td>
Entity shadow color - this is just a sugarcoat to access the default shadow color style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_ShadowOffset">ShadowOffset</a></td><td>
Entity shadow offset - this is just a sugarcoat to access the default shadow offset style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_ShadowScale">ShadowScale</a></td><td>
Entity shadow scale - this is just a sugarcoat to access the default shadow scale style property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Size">Size</a></td><td>
Entity current size property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_PanelBase_Skin">Skin</a></td><td>
Set / get current panel skin.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_SpaceAfter">SpaceAfter</a></td><td>
Extra space (in pixels) to reserve *after* this entity when using Auto Anchors.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_SpaceBefore">SpaceBefore</a></td><td>
Extra space (in pixels) to reserve *before* this entity when using Auto Anchors.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_State">State</a></td><td>
Current entity state (default / mouse hover / mouse down..).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Entities_Entity_Visible">Visible</a></td><td>
Set / get visibility.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr></table>&nbsp;
<a href="#selectlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_AddChild">AddChild</a></td><td>
Add a child entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_AddItem">AddItem(String)</a></td><td>
Add value to list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_AddItem_1">AddItem(String, Int32)</a></td><td>
Add value to list at a specific index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_AfterDrawChildren">AfterDrawChildren</a></td><td>
Called after drawing child entities of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_AttachAnimator">AttachAnimator</a></td><td>
Add animator to this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_BeforeDrawChildren">BeforeDrawChildren</a></td><td>
Called before drawing child entities of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_BringToFront">BringToFront</a></td><td>
Bring this entity to be on front (inside its parent).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_CalcActualSizeInPixels">CalcActualSizeInPixels</a></td><td>
Takes a size value in vector, that can be in percents or units, and convert it to absolute size in pixels. For example, if given size is 0.5f this will calculate it to be half its parent size, as it should be.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_CalcDestRect">CalcDestRect</a></td><td>
Calculate and return the destination rectangle, eg the space this entity is rendered on.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_CalcInternalRect">CalcInternalRect</a></td><td>
Calculate and return the internal destination rectangle (note: this relay on the dest rect having a valid value first).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_ClearChildren">ClearChildren</a></td><td>
Remove all children entities.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_ClearItems">ClearItems</a></td><td>
Remove all items from the list.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoAfterUpdate">DoAfterUpdate</a></td><td>
Called every frame after update.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoBeforeUpdate">DoBeforeUpdate</a></td><td>
Called every frame before update.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnClick">DoOnClick</a></td><td>
Handle mouse click event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnFirstUpdate">DoOnFirstUpdate</a></td><td>
Call this function when the first update occures.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnFocusChange">DoOnFocusChange</a></td><td>
Called every time this entity is focused / unfocused.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnMouseDown">DoOnMouseDown</a></td><td>
Handle mouse down event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnMouseEnter">DoOnMouseEnter</a></td><td>
Handle mouse enter event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnMouseLeave">DoOnMouseLeave</a></td><td>
Handle mouse leave event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnMouseReleased">DoOnMouseReleased</a></td><td>
Handle mouse up event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnMouseWheelScroll">DoOnMouseWheelScroll</a></td><td>
Handle when mouse wheel scroll and this entity is the active entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnStartDrag">DoOnStartDrag</a></td><td>
Handle start dragging event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnStopDrag">DoOnStopDrag</a></td><td>
Handle end dragging event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnValueChange">DoOnValueChange</a></td><td>
Handle value change event (for entities with value).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoOnVisibilityChange">DoOnVisibilityChange</a></td><td>
Called every time the visibility property of this entity changes.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoWhileDragging">DoWhileDragging</a></td><td>
Handle the while-dragging event.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoWhileMouseDown">DoWhileMouseDown</a></td><td>
Handle mouse down event, called every frame while down.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoWhileMouseHover">DoWhileMouseHover</a></td><td>
Handle mouse hover event, called every frame while hover.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DoWhileMouseHoverOrDown">DoWhileMouseHoverOrDown</a></td><td>
Handle mouse hover or down event, called every frame while hover.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_PanelBase_Draw">Draw</a></td><td>
Draw this panel.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DrawChildren">DrawChildren</a></td><td>
Draw all children.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DrawDebugStuff">DrawDebugStuff</a></td><td>
Draw debug stuff for this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_DrawEntity">DrawEntity</a></td><td>
Draw the entity.
 (Overrides <a href="M_GeonBit_UI_Entities_PanelBase_DrawEntity">PanelBase.DrawEntity(SpriteBatch, DrawPhase)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DrawEntityOutline">DrawEntityOutline</a></td><td>
Draw entity outline.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_DrawEntityShadow">DrawEntityShadow</a></td><td>
Draw entity shadow (if defined shadow).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_PanelBase_Finalize">Finalize</a></td><td>
Panel destructor.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_Find__1">Find(T)(String, Boolean)</a></td><td>
Find and return first occurance of a child entity with a given identifier and specific type.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetActiveStyle">GetActiveStyle</a></td><td>
Return stylesheet property for current entity state (or default if undefined for state).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetActualDestRect">GetActualDestRect</a></td><td>
Return actual destination rectangle. This can be override and implemented by things like Paragraph, where the actual destination rect is based on text content, font and word-wrap.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetDestRectForAutoAnchors">GetDestRectForAutoAnchors</a></td><td>
Return the actual dest rect for auto-anchoring purposes. This is useful for things like DropDown, that when opened they take a larger part of the screen, but we don't want it to push down other entities.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetMousePos">GetMousePos</a></td><td>
Get current mouse position.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetPreviousEntity">GetPreviousEntity</a></td><td>
Return the entity before this one in parent container, aka the next older sibling.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetRelativeOffset">GetRelativeOffset</a></td><td>
Return the relative offset, in pixels, from parent top-left corner.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetSortedChildren">GetSortedChildren</a></td><td>
Return children in a sorted list by priority.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_GetStyleProperty">GetStyleProperty</a></td><td>
Return stylesheet property for a given state.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_InitAfterDeserialize">InitAfterDeserialize</a></td><td>
Special init after deserializing entity from file.
 (Overrides <a href="M_GeonBit_UI_Entities_Entity_InitAfterDeserialize">Entity.InitAfterDeserialize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_IsDeepChildOf">IsDeepChildOf</a></td><td>
Check if this entity is a descendant of another entity. This goes up all the way to root.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_IsDisabled">IsDisabled</a></td><td>
Return if this entity is currently disabled, due to self or one of the parents / grandparents being disabled.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_IsLocked">IsLocked</a></td><td>
Return if this entity is currently locked, due to self or one of the parents / grandparents being locked.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_IsNaturallyInteractable">IsNaturallyInteractable</a></td><td>
Is the list a natrually-interactable entity.
 (Overrides <a href="M_GeonBit_UI_Entities_Entity_IsNaturallyInteractable">Entity.IsNaturallyInteractable()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_IsTouching">IsTouching</a></td><td>
Test if a given point is inside entity's boundaries.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_IsVisible">IsVisible</a></td><td>
Return if this entity is currently visible, eg this and all its parents and grandparents are visible.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_IterateChildren">IterateChildren</a></td><td>
Iterate over children and call 'callback' for every direct child of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_MarkAsDirty">MarkAsDirty</a></td><td>
Mark that this entity boundaries or style changed and it need to recalculate cached destination rect and other things.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_MatchHeightToList">MatchHeightToList</a></td><td>
Calculate the height of the select list to match the height of all the items in it.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_OnAfterDraw">OnAfterDraw</a></td><td>
Called every frame after drawing is done.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_OnBeforeDraw">OnBeforeDraw</a></td><td>
Called every frame before drawing is done.
 (Overrides <a href="M_GeonBit_UI_Entities_Entity_OnBeforeDraw">Entity.OnBeforeDraw(SpriteBatch)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_OnCreatedListParagraph">OnCreatedListParagraph</a></td><td>
Called for every new paragraph entity created as part of the list, to allow children classes to add extra processing etc to list labels.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_OnListChanged">OnListChanged</a></td><td>
Called every time the list itself changes (items added / removed).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_OnResize">OnResize</a></td><td>
When list is resized (also called on init), create the labels to show item values and init graphical stuff.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_PropagateEventsTo">PropagateEventsTo(DropDown)</a></td><td>
Propagate all events trigger by this entity to a given other entity. For example, if "OnClick" will be called on this entity, it will trigger OnClick on 'other' as well.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_PropagateEventsTo">PropagateEventsTo(Entity)</a></td><td>
Propagate all events trigger by this entity to a given other entity. For example, if "OnClick" will be called on this entity, it will trigger OnClick on 'other' as well.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_PropagateEventsTo_1">PropagateEventsTo(SelectList)</a></td><td>
Propagate all events trigger by this entity to a given other entity. For example, if "OnClick" will be called on this entity, it will trigger OnClick on 'other' as well.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_RemoveAnimator">RemoveAnimator</a></td><td>
Remove animator from entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_RemoveChild">RemoveChild</a></td><td>
Remove child entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_RemoveFromParent">RemoveFromParent</a></td><td>
Remove this entity from its parent.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_RemoveItem">RemoveItem(Int32)</a></td><td>
Remove item from the list, by index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_RemoveItem_1">RemoveItem(String)</a></td><td>
Remove value from the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_scrollToEnd">scrollToEnd</a></td><td>
Move scrollbar to last item in list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_ScrollToSelected">ScrollToSelected</a></td><td>
Move scrollbar to currently selected item.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_Select_1">Select(String)</a></td><td>
Select list item by value.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_Select">Select(Int32, Boolean)</a></td><td>
Select list item by index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_SendToBack">SendToBack</a></td><td>
Push this entity to the back (inside its parent).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_SetAnchorAndOffset">SetAnchorAndOffset</a></td><td>
Set the position and anchor of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_PanelBase_SetCustomSkin">SetCustomSkin</a></td><td>
Override the default theme textures and set a custom skin for this specific button.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_SetHeightBasedOnChildren">SetHeightBasedOnChildren</a></td><td>
Set the panel's height to match its children automatically. Note: to make this happen on its own every frame, set the 'AdjustHeightAutomatically' property to true.
 (Overrides <a href="M_GeonBit_UI_Entities_PanelBase_SetHeightBasedOnChildren">PanelBase.SetHeightBasedOnChildren()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_SetStyleProperty">SetStyleProperty</a></td><td>
Set a stylesheet property.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_ToEntitiesDictionary">ToEntitiesDictionary</a></td><td>
Create and return a dictionary of entities, where key is Identifier and value is the entity. This will include self + all children (and their children), and will only include entities that have Identifier property defined. Note: if multiple entities share the same identifier, the deepest entity in hirarchy will end up in dict.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_SelectList_Unselect">Unselect</a></td><td>
Clear current selection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_Update">Update</a></td><td>
Called every frame to update entity state and call events.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_UpdateAnimators">UpdateAnimators</a></td><td>
Update all animators attached to this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_UpdateChildren">UpdateChildren</a></td><td>
Called every frame to update the children of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_UpdateDestinationRects">UpdateDestinationRects</a></td><td>
Update dest rect and internal dest rect. This is called internally whenever a change is made to the entity or its parent.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Entities_Entity_UpdateDestinationRectsIfDirty">UpdateDestinationRectsIfDirty</a></td><td>
Update dest rect and internal dest rect, but only if needed (eg if something changed since last update).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Entities_Entity_UpdateStyle">UpdateStyle</a></td><td>
Update the entire stylesheet from a different stylesheet.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr></table>&nbsp;
<a href="#selectlist-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__anchor">_anchor</a></td><td>
Anchor to position this entity based on (see Anchor enum for more info).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__children">_children</a></td><td>
List of child elements.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_PanelBase__customFrame">_customFrame</a></td><td>
Custom frame size to use with optional custom texture.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_PanelBase__customTexture">_customTexture</a></td><td>
Optional alternative texture to use with this panel.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__destRectInternal">_destRectInternal</a></td><td>
Currently calculated internal destination rect (eg the region this entity children are positioned in).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__entityState">_entityState</a></td><td>
Current entity state.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__indexInParent">_indexInParent</a></td><td>
Index inside parent.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__isInteractable">_isInteractable</a></td><td>
Is the entity currently interactable.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__isMouseOver">_isMouseOver</a></td><td>
Is mouse currently pointing on this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__lastScrollVal">_lastScrollVal</a></td><td>
Last known scroll value, when entities are inside scrollable panels.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__offset">_offset</a></td><td>
Offset, in pixels, from the anchor position.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__parent">_parent</a></td><td>
The direct parent of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__size">_size</a></td><td>
Entity size (in pixels). Value of 0 will take parent's full size. -1 will take defaults.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_AddWhenClipping">AddWhenClipping</a></td><td>
String to append when clipping items width.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_PanelBase_AdjustHeightAutomatically">AdjustHeightAutomatically</a></td><td>
If true, will set panel height automatically based on children. Note: this will change the Size.Y property every time children under this panel change.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_AfterDraw">AfterDraw</a></td><td>
Callback to execute every frame after this entity is rendered.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_AfterUpdate">AfterUpdate</a></td><td>
Callback to execute every frame after this entity updates.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_AllowReselectValue">AllowReselectValue</a></td><td>
If true and user clicks on the item currently selected item, it will still invoke value change event as if a new value was selected.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_AttachedData">AttachedData</a></td><td>
Optional data you can attach to this entity and retrieve later (for example when handling events).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_BeforeDraw">BeforeDraw</a></td><td>
Callback to execute every frame before this entity is rendered.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_BeforeUpdate">BeforeUpdate</a></td><td>
Callback to execute every frame before this entity updates.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_ClickThrough">ClickThrough</a></td><td>
If this boolean is true, events will just "go through" this entity to its children or entities behind it. This bool comes to solve conditions where you have two panels without skin that hide each other but you want users to be able to click on the bottom panel through the upper panel, provided it doesn't hit any of the first panel's children.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_ClipTextIfOverflow">ClipTextIfOverflow</a></td><td>
If true and an item in the list is too long for its width, the list will cut its value to fit width.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Entities_SelectList_DefaultParagraphStyle">DefaultParagraphStyle</a></td><td>
Default styling for select list labels. Note: loaded from UI theme xml file.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Entities_SelectList_DefaultStyle">DefaultStyle</a></td><td>
Default styling for the select list itself. Note: loaded from UI theme xml file.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity_DoEventsIfDirectParentIsLocked">DoEventsIfDirectParentIsLocked</a></td><td>
If this set to true, this entity will still react to events if its direct parent is locked. This setting is mostly for scrollbars etc, that even if parent is locked should still be scrollable.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_Enabled">Enabled</a></td><td>
Is the entity currently enabled? If false, will not be interactive and be rendered with a greyscale effect.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_ExtraMargin">ExtraMargin</a></td><td>
Adds extra space outside the dest rect for collision detection. In other words, if extra margin is set to 10 and the user points with its mouse 5 pixels above this entity, it would still think the user points on the entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_ExtraSpaceBetweenLines">ExtraSpaceBetweenLines</a></td><td>
Extra space (in pixels) between items on Y axis.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_Identifier">Identifier</a></td><td>
Optional identifier you can attach to entities so you can later search and retrieve by.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_InheritParentState">InheritParentState</a></td><td>
If true, this entity will always inherit its parent state. This is useful for stuff like a paragraph that's attached to a button etc. NOTE!!! entities that inherit parent state will not trigger any events either.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_ItemsScale">ItemsScale</a></td><td>
Scale items in list.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_LimitDraggingToParentBoundaries">LimitDraggingToParentBoundaries</a></td><td>
If true, users will not be able to drag this entity outside its parent boundaries.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_Locked">Locked</a></td><td>
If true, this entity and its children will not respond to events (but will be drawn normally, unlike when disabled).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_LockedItems">LockedItems</a></td><td>
Optional dictionary of list indexes you want to lock. Every item in this dictionary set to true will be locked and user won't be able to select it.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_LockSelection">LockSelection</a></td><td>
When set to true, users cannot change the currently selected value. Note: unlike the basic entity "Locked" that prevent all input from entity and its children, this method of locking will still allow users to scroll through the list, thus making it useable as a read-only list entity.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_MaxItems">MaxItems</a></td><td>
If provided, will not be able to add any more of this number of items.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnClick">OnClick</a></td><td>
Callback to execute when user clicks on this entity (eg release mouse over it).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnFocusChange">OnFocusChange</a></td><td>
Callback to execute every time this entity focus / unfocus.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_SelectList_OnListChange">OnListChange</a></td><td>
Special callback to execute when list size changes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnMouseDown">OnMouseDown</a></td><td>
Callback to execute when mouse button is pressed over this entity (called once when button is pressed).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnMouseEnter">OnMouseEnter</a></td><td>
Callback to execute when mouse start hovering over this entity (eg enters its region).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnMouseLeave">OnMouseLeave</a></td><td>
Callback to execute when mouse stop hovering over this entity (eg leaves its region).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnMouseReleased">OnMouseReleased</a></td><td>
Callback to execute when mouse button is released over this entity (called once when button is released).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnMouseWheelScroll">OnMouseWheelScroll</a></td><td>
Callback to execute when mouse wheel scrolls and this entity is the active entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnRightClick">OnRightClick</a></td><td>
Callback to execute when user clicks on this entity with right mouse button (eg release mouse over it).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnRightMouseDown">OnRightMouseDown</a></td><td>
Callback to execute when right mouse button is pressed over this entity (called once when button is pressed).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnStartDrag">OnStartDrag</a></td><td>
Called when entity starts getting dragged (only if draggable).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnStopDrag">OnStopDrag</a></td><td>
Called when entity stop getting dragged (only if draggable).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnValueChange">OnValueChange</a></td><td>
Callback to execute when entity value changes (relevant only for entities with value).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnVisiblityChange">OnVisiblityChange</a></td><td>
Callback to execute every time the visibility of this entity changes (also invokes when parent becomes invisible / visible again).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_PriorityBonus">PriorityBonus</a></td><td>
Optional extra drawing priority, to bring certain objects before others.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_PromiscuousClicksMode">PromiscuousClicksMode</a></td><td>
If in promiscuous mode, mouse button is pressed *outside* the entity and then released on the entity, click event will be fired. If false, in order to fire click event the mouse button must be pressed AND released over this entity (but can travel outside while being held down, as long as its released inside). Note: Windows default behavior is non promiscuous mode.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_ToolTipText">ToolTipText</a></td><td>
Optional tooltip text to show if the user points on this entity for long enough.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_UseActualSizeForCollision">UseActualSizeForCollision</a></td><td>
If true (default), will use the actual object size for collision detection. If false, will use the size property. This is useful for paragraphs, for example, where the actual width is based on text content and can vary and be totally different than the size set in the constructor.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_WhileDragging">WhileDragging</a></td><td>
Called every frame while the entity is being dragged.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_WhileMouseDown">WhileMouseDown</a></td><td>
Callback to execute every frame while mouse button is pressed over the entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_WhileMouseHover">WhileMouseHover</a></td><td>
Callback to execute every frame while mouse is hovering over the entity (not called while mouse button is down).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_WhileMouseHoverOrDown">WhileMouseHoverOrDown</a></td><td>
Callback to execute every frame while mouse is hovering over the entity, even if mouse is down.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_WhileRightMouseDown">WhileRightMouseDown</a></td><td>
Callback to execute every frame while right mouse button is pressed over the entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr></table>&nbsp;
<a href="#selectlist-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />