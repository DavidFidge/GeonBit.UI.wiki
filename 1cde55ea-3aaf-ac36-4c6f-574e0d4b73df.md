# Header Fields
 

The <a href="3cd7027e-7826-8e33-c9dc-8102ad990632">Header</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="2db2d72e-926d-3095-b850-901a28f68cbe">_actualScale</a></td><td>
Calculated, final text scale.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="c4b71dab-e7c2-790d-c9dd-b74aba23125a">_anchor</a></td><td>
Anchor to position this entity based on (see Anchor enum for more info).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="6fb087fe-af8c-613a-e4bc-9143dfbe83a2">_children</a></td><td>
List of child elements.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="f43490c5-5768-c4a3-978e-124434d13e1d">_currFont</a></td><td>
Current font used.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="489beb8a-2084-fada-72fc-f485b3574fe9">_destRectInternal</a></td><td>
Currently calculated internal destination rect (eg the region this entity children are positioned in).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="0d741b3f-5bd5-4545-4d3b-464bdb91baea">_entityState</a></td><td>
Current entity state.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="1e86449b-00c9-4b47-45ad-bede0f6a9340">_fontOrigin</a></td><td>
Calculated font draw origin.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="ec5709d5-2481-dc12-8723-3ae188a67a12">_indexInParent</a></td><td>
Index inside parent.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="ece8af3c-3d88-2db7-82e0-86def87b3fbb">_isInteractable</a></td><td>
Is the entity currently interactable.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="1d6c2874-2779-2670-370b-c68ae28ce2cd">_isMouseOver</a></td><td>
Is mouse currently pointing on this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="813b58a1-b52a-375d-80dc-c601fb5672cd">_lastScrollVal</a></td><td>
Last known scroll value, when entities are inside scrollable panels.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="9c9bd2df-f819-0695-ec45-fb0915aae235">_offset</a></td><td>
Offset, in pixels, from the anchor position.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="eecdb861-d8a0-6c82-fd32-a6eaa68d10f1">_parent</a></td><td>
The direct parent of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="56e0143d-90f5-c342-d0fb-166c4aaa1765">_position</a></td><td>
Calculated text position.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="91f077b0-0c5c-e206-fea0-ee2436adb933">_processedText</a></td><td>
Actual processed text to display (after word-wrap etc).
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="43f4517e-3d41-18be-5b2b-5d72c20643a2">_size</a></td><td>
Entity size (in pixels). Value of 0 will take parent's full size. -1 will take defaults.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="260e1f89-48bf-6ea4-65e8-1b16836a5a23">_text</a></td><td>
Paragraph's current text.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="c0f112b0-d185-7197-6a2d-9752db28e536">AfterDraw</a></td><td>
Callback to execute every frame after this entity is rendered.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="d2fbaacf-e4cd-05e9-b087-fd373fd8543a">AfterUpdate</a></td><td>
Callback to execute every frame after this entity updates.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="362f8174-bd23-a01c-d6fb-958ff772a43a">AttachedData</a></td><td>
Optional data you can attach to this entity and retrieve later (for example when handling events).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="2dc828e2-6e0f-1c35-0792-35bf3630899a">BackgroundColor</a></td><td>
Optional background color for text.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="c5a4758a-29ca-99f1-02ba-75969778c93c">BackgroundColorPadding</a></td><td>
Extra padding for background color.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="1b29b36f-0cea-1863-d29e-d7dab4ba6068">BackgroundColorUseBoxSize</a></td><td>
If true and have background color, will use the paragraph box size for it instead of the text actual size.
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="10ffa564-1cc1-d08d-c240-0ec5a28c0aeb">BeforeDraw</a></td><td>
Callback to execute every frame before this entity is rendered.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="0833a267-c9cf-3aa2-15fa-b9e59f362191">BeforeUpdate</a></td><td>
Callback to execute every frame before this entity updates.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="69a950e5-2be8-0669-6f2f-ac3135bf80a7">ClickThrough</a></td><td>
If this boolean is true, events will just "go through" this entity to its children or entities behind it. This bool comes to solve conditions where you have two panels without skin that hide each other but you want users to be able to click on the bottom panel through the upper panel, provided it doesn't hit any of the first panel's children.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="750ac6e3-2e7f-433b-fc5c-425dc23bb981">DefaultStyle</a></td><td>
Default styling for headers. Remember that header is a subclass of Paragraph and has its basic styline. Note: loaded from UI theme xml file.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="8faf3513-1f00-2427-de65-e1e15a8df038">DoEventsIfDirectParentIsLocked</a></td><td>
If this set to true, this entity will still react to events if its direct parent is locked. This setting is mostly for scrollbars etc, that even if parent is locked should still be scrollable.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="280f0265-924c-b5a0-95a2-fccaad378345">Enabled</a></td><td>
Is the entity currently enabled? If false, will not be interactive and be rendered with a greyscale effect.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="ae9b7d5c-aff3-4ec3-b875-2d9587a54f6d">ExtraMargin</a></td><td>
Adds extra space outside the dest rect for collision detection. In other words, if extra margin is set to 10 and the user points with its mouse 5 pixels above this entity, it would still think the user points on the entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="e155c23c-01d7-4802-1a06-2a5d26dcabf8">FontOverride</a></td><td>
An optional font you can set to override the default fonts. NOTE! Only monospace fonts are supported!
 (Inherited from <a href="24af0399-fd5b-b731-0c3f-897369a1eeb9">Paragraph</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="a44bc1d8-3bb4-3066-54b5-3212556fc869">Identifier</a></td><td>
Optional identifier you can attach to entities so you can later search and retrieve by.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="70d7212c-6f80-b3dc-dfec-4020cc101dba">InheritParentState</a></td><td>
If true, this entity will always inherit its parent state. This is useful for stuff like a paragraph that's attached to a button etc. NOTE!!! entities that inherit parent state will not trigger any events either.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="5afa8735-71b8-4071-9ff3-926edec3010b">LimitDraggingToParentBoundaries</a></td><td>
If true, users will not be able to drag this entity outside its parent boundaries.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="4e0314f2-4282-2619-6079-90be70de7073">Locked</a></td><td>
If true, this entity and its children will not respond to events (but will be drawn normally, unlike when disabled).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="5c27f876-f141-ba0b-7236-9f7284dc8233">OnClick</a></td><td>
Callback to execute when user clicks on this entity (eg release mouse over it).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="20d221de-5702-a852-777f-00b45e5e5fc9">OnFocusChange</a></td><td>
Callback to execute every time this entity focus / unfocus.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="9ae2d439-9280-574e-2fbd-148d466454d1">OnMouseDown</a></td><td>
Callback to execute when mouse button is pressed over this entity (called once when button is pressed).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="0ddb9e66-ecfe-3741-bbd1-9a02d1eefc7c">OnMouseEnter</a></td><td>
Callback to execute when mouse start hovering over this entity (eg enters its region).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="1e8d8207-f285-76f9-f029-0298270333de">OnMouseLeave</a></td><td>
Callback to execute when mouse stop hovering over this entity (eg leaves its region).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="5a12a329-f85d-d2c1-9ee8-e0764605edad">OnMouseReleased</a></td><td>
Callback to execute when mouse button is released over this entity (called once when button is released).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="7c5ae9ad-ede9-b203-6e31-6261c541e159">OnMouseWheelScroll</a></td><td>
Callback to execute when mouse wheel scrolls and this entity is the active entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="0eed6d55-9339-787a-4d7a-350e8b89e347">OnRightClick</a></td><td>
Callback to execute when user clicks on this entity with right mouse button (eg release mouse over it).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="b3b8e146-2822-0ecc-4f85-0d2e222c66a2">OnRightMouseDown</a></td><td>
Callback to execute when right mouse button is pressed over this entity (called once when button is pressed).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="64afa377-88ef-e611-ee47-9d29e40ef9c0">OnStartDrag</a></td><td>
Called when entity starts getting dragged (only if draggable).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="7cbb0d51-3923-3b0f-140c-d9f459aef40d">OnStopDrag</a></td><td>
Called when entity stop getting dragged (only if draggable).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="7db4e375-ac4d-183a-359c-d9179fe6c60c">OnValueChange</a></td><td>
Callback to execute when entity value changes (relevant only for entities with value).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="40187faf-84ec-8dd9-8f4b-a66704b1f2da">OnVisiblityChange</a></td><td>
Callback to execute every time the visibility of this entity changes (also invokes when parent becomes invisible / visible again).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="3d07b928-7a2f-d626-d648-edb48d02121b">PriorityBonus</a></td><td>
Optional extra drawing priority, to bring certain objects before others.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="c2d00cea-4708-88d1-758f-20c8763ede69">PromiscuousClicksMode</a></td><td>
If in promiscuous mode, mouse button is pressed *outside* the entity and then released on the entity, click event will be fired. If false, in order to fire click event the mouse button must be pressed AND released over this entity (but can travel outside while being held down, as long as its released inside). Note: Windows default behavior is non promiscuous mode.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="2b7e9aba-251b-3a1a-c533-262f346c3e96">ToolTipText</a></td><td>
Optional tooltip text to show if the user points on this entity for long enough.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="a07a51b4-62a4-7949-bc7b-03baedc3bb47">UseActualSizeForCollision</a></td><td>
If true (default), will use the actual object size for collision detection. If false, will use the size property. This is useful for paragraphs, for example, where the actual width is based on text content and can vary and be totally different than the size set in the constructor.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="2d4b1f78-5557-ad72-5ad4-68112e553882">WhileDragging</a></td><td>
Called every frame while the entity is being dragged.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="4ffa18b5-4cad-b137-d297-07dd671f8a31">WhileMouseDown</a></td><td>
Callback to execute every frame while mouse button is pressed over the entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="63b4d33f-73f1-4361-1201-f6880c7092f6">WhileMouseHover</a></td><td>
Callback to execute every frame while mouse is hovering over the entity (not called while mouse button is down).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="37ec24de-58be-0766-44fd-aa1f5224ec39">WhileMouseHoverOrDown</a></td><td>
Callback to execute every frame while mouse is hovering over the entity, even if mouse is down.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="908a85ab-0a3f-ae00-646e-baf77ab8f5c5">WhileRightMouseDown</a></td><td>
Callback to execute every frame while right mouse button is pressed over the entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr></table>&nbsp;
<a href="#header-fields">Back to Top</a>

## See Also


#### Reference
<a href="3cd7027e-7826-8e33-c9dc-8102ad990632">Header Class</a><br /><a href="2d12f21f-7a4f-350a-efdd-0491767c34c8">GeonBit.UI.Entities Namespace</a><br />