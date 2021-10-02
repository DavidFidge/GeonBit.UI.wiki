# TextInput Fields
 

The <a href="T_GeonBit_UI_Entities_TextInput">TextInput</a> type exposes the following members.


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
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_TextInput__multiLine">_multiLine</a></td><td>
If false, it will only allow one line input.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__offset">_offset</a></td><td>
Offset, in pixels, from the anchor position.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__parent">_parent</a></td><td>
The direct parent of this entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity__size">_size</a></td><td>
Entity size (in pixels). Value of 0 will take parent's full size. -1 will take defaults.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_PanelBase_AdjustHeightAutomatically">AdjustHeightAutomatically</a></td><td>
If true, will set panel height automatically based on children. Note: this will change the Size.Y property every time children under this panel change.
 (Inherited from <a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_AfterDraw">AfterDraw</a></td><td>
Callback to execute every frame after this entity is rendered.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_AfterUpdate">AfterUpdate</a></td><td>
Callback to execute every frame after this entity updates.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_AttachedData">AttachedData</a></td><td>
Optional data you can attach to this entity and retrieve later (for example when handling events).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_BeforeDraw">BeforeDraw</a></td><td>
Callback to execute every frame before this entity is rendered.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_BeforeUpdate">BeforeUpdate</a></td><td>
Callback to execute every frame before this entity updates.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Entities_TextInput_CaretBlinkingSpeed">CaretBlinkingSpeed</a></td><td>
How fast to blink caret when text input is selected.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_CharactersLimit">CharactersLimit</a></td><td>
Set to any number to limit input by characters count. Note: this will only take effect when user insert input, if you set value programmatically it will be ignored.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_ClickThrough">ClickThrough</a></td><td>
If this boolean is true, events will just "go through" this entity to its children or entities behind it. This bool comes to solve conditions where you have two panels without skin that hide each other but you want users to be able to click on the bottom panel through the upper panel, provided it doesn't hit any of the first panel's children.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Entities_TextInput_DefaultParagraphStyle">DefaultParagraphStyle</a></td><td>
Default style for paragraph that show current value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Entities_TextInput_DefaultPlaceholderStyle">DefaultPlaceholderStyle</a></td><td>
Default style for the placeholder paragraph.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Entities_TextInput_DefaultStyle">DefaultStyle</a></td><td>
Default styling for the text input itself. Note: loaded from UI theme xml file.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GeonBit_UI_Entities_Entity_DoEventsIfDirectParentIsLocked">DoEventsIfDirectParentIsLocked</a></td><td>
If this set to true, this entity will still react to events if its direct parent is locked. This setting is mostly for scrollbars etc, that even if parent is locked should still be scrollable.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_Enabled">Enabled</a></td><td>
Is the entity currently enabled? If false, will not be interactive and be rendered with a greyscale effect.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_ExtraMargin">ExtraMargin</a></td><td>
Adds extra space outside the dest rect for collision detection. In other words, if extra margin is set to 10 and the user points with its mouse 5 pixels above this entity, it would still think the user points on the entity.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_HideInputWithChar">HideInputWithChar</a></td><td>
If provided, hide input and replace it with the given character. This is useful for stuff like password input field.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_Identifier">Identifier</a></td><td>
Optional identifier you can attach to entities so you can later search and retrieve by.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_InheritParentState">InheritParentState</a></td><td>
If true, this entity will always inherit its parent state. This is useful for stuff like a paragraph that's attached to a button etc. NOTE!!! entities that inherit parent state will not trigger any events either.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_LimitBySize">LimitBySize</a></td><td>
If true, will limit max input length to fit textbox size. Note: this will only take effect when user insert input, if you set value programmatically it will be ignored.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_LimitDraggingToParentBoundaries">LimitDraggingToParentBoundaries</a></td><td>
If true, users will not be able to drag this entity outside its parent boundaries.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_Locked">Locked</a></td><td>
If true, this entity and its children will not respond to events (but will be drawn normally, unlike when disabled).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnClick">OnClick</a></td><td>
Callback to execute when user clicks on this entity (eg release mouse over it).
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnFocusChange">OnFocusChange</a></td><td>
Callback to execute every time this entity focus / unfocus.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_OnMouseDown">OnMouseDown</a></td><td>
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
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_PlaceholderParagraph">PlaceholderParagraph</a></td><td>
A placeholder paragraph to show when text input is empty.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_PriorityBonus">PriorityBonus</a></td><td>
Optional extra drawing priority, to bring certain objects before others.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_PromiscuousClicksMode">PromiscuousClicksMode</a></td><td>
If in promiscuous mode, mouse button is pressed *outside* the entity and then released on the entity, click event will be fired. If false, in order to fire click event the mouse button must be pressed AND released over this entity (but can travel outside while being held down, as long as its released inside). Note: Windows default behavior is non promiscuous mode.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_TextParagraph">TextParagraph</a></td><td>
The Paragraph object showing current text value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_ToolTipText">ToolTipText</a></td><td>
Optional tooltip text to show if the user points on this entity for long enough.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_UseActualSizeForCollision">UseActualSizeForCollision</a></td><td>
If true (default), will use the actual object size for collision detection. If false, will use the size property. This is useful for paragraphs, for example, where the actual width is based on text content and can vary and be totally different than the size set in the constructor.
 (Inherited from <a href="T_GeonBit_UI_Entities_Entity">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_Validators">Validators</a></td><td>
List of validators to apply on text input.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_TextInput_ValueWhenEmpty">ValueWhenEmpty</a></td><td>
If provided, will automatically put this value whenever the user leave the input box and its empty.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Entities_Entity_WhileDragging">WhileDragging</a></td><td>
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
<a href="#textinput-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GeonBit_UI_Entities_TextInput">TextInput Class</a><br /><a href="N_GeonBit_UI_Entities">GeonBit.UI.Entities Namespace</a><br />