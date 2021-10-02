# UserInterface Fields
 

The <a href="T_GeonBit_UI_UserInterface">UserInterface</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_UserInterface_Active">Active</a></td><td>
The currently active user interface instance.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_ActiveEntity">ActiveEntity</a></td><td>
Current active entity, eg last entity user interacted with.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_AfterDraw">AfterDraw</a></td><td>
Callback to execute every frame after entity is rendered.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_AfterUpdate">AfterUpdate</a></td><td>
Callback to execute every frame after entity update.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_BeforeDraw">BeforeDraw</a></td><td>
Callback to execute every frame before entity is rendered.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_BeforeUpdate">BeforeUpdate</a></td><td>
Callback to execute every frame before entity update.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_BlendState">BlendState</a></td><td>
Blend state to use when rendering UI.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_CursorScale">CursorScale</a></td><td>
Cursor rendering size.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_DebugDraw">DebugDraw</a></td><td>
If true, will add debug rendering to UI.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_UserInterface_DefaultParagraph">DefaultParagraph</a></td><td>
Create a default paragraph instance. GeonBit.UI entities use this method when need to create a paragraph, so you can override this to change which paragraph type the built-in entities will use by-default (for example Buttons text, SelectList items, etc.).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_DrawUtils">DrawUtils</a></td><td>
Draw utils helper. Contain general drawing functionality and handle effects replacement.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_GenerateTooltipFunc">GenerateTooltipFunc</a></td><td>
The function used to generate tooltip text on entities.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_IncludeCursorInRenderTarget">IncludeCursorInRenderTarget</a></td><td>
If using render targets, should the curser be rendered inside of it? If false, cursor will draw outside the render target, when presenting it.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_KeyboardInputProvider">KeyboardInputProvider</a></td><td>
The object that provide keyboard and typing input for GeonBit UI. By default it uses internal implementation that uses MonoGame keyboard input. If you want to use alternative typing methods, you can override and replace this instance with your own object that emulates keyboard input.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_MouseInputProvider">MouseInputProvider</a></td><td>
The object that provide mouse input for GeonBit UI. By default it uses internal implementation that uses MonoGame mouse input. If you want to use things like Touch input, you can override and replace this instance with your own object that emulates mouse input from different sources.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnClick">OnClick</a></td><td>
Callback to execute when user clicks on an entity (eg release mouse over it).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnEntitySpawn">OnEntitySpawn</a></td><td>
Callback to execute every time a new entity is spawned (note: spawn = first time Update() is called on this entity).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnFocusChange">OnFocusChange</a></td><td>
Callback to execute every time an entity focus changes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnMouseDown">OnMouseDown</a></td><td>
Callback to execute when mouse button is pressed over an entity (called once when button is pressed).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnMouseEnter">OnMouseEnter</a></td><td>
Callback to execute when mouse start hovering over an entity (eg enters its region).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnMouseLeave">OnMouseLeave</a></td><td>
Callback to execute when mouse stop hovering over an entity (eg leaves its region).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnMouseReleased">OnMouseReleased</a></td><td>
Callback to execute when mouse button is released over an entity (called once when button is released).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnMouseWheelScroll">OnMouseWheelScroll</a></td><td>
Callback to execute when mouse wheel scrolls and an entity is the active entity.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnRightClick">OnRightClick</a></td><td>
Callback to execute when user clicks on an entity with right mouse button (eg release mouse over it).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnRightMouseDown">OnRightMouseDown</a></td><td>
Callback to execute when right mouse button is pressed over an entity (called once when button is pressed).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnStartDrag">OnStartDrag</a></td><td>
Called when entity starts getting dragged (only if draggable).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnStopDrag">OnStopDrag</a></td><td>
Called when entity stop getting dragged (only if draggable).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnValueChange">OnValueChange</a></td><td>
Callback to execute when any entity value changes (relevant only for entities with value).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_OnVisiblityChange">OnVisiblityChange</a></td><td>
Callback to execute every time the visibility property of an entity change.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_RenderTargetTransformMatrix">RenderTargetTransformMatrix</a></td><td>
Optional transformation matrix to apply when drawing with render targets.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_SamplerState">SamplerState</a></td><td>
Sampler state to use when rendering UI.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_ScreenHeight">ScreenHeight</a></td><td>
Screen height.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_ScreenWidth">ScreenWidth</a></td><td>
Screen width.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_ShowCursor">ShowCursor</a></td><td>
Whether or not to draw the cursor.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_SilentSoftErrors">SilentSoftErrors</a></td><td>
If true, GeonBit.UI will not raise exceptions on sanity checks, validations, and errors which are not critical. For example, trying to select a value that doesn't exist from a list would do nothing instead of throwing exception.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_UserInterface_TimeToShowTooltipText">TimeToShowTooltipText</a></td><td>
How long to wait before showing tooltip texts.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_UserInterface_VERSION">VERSION</a></td><td>
Current GeonBit.UI version identifier.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_WhileDragging">WhileDragging</a></td><td>
Called every frame while entity is being dragged.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_WhileMouseDown">WhileMouseDown</a></td><td>
Callback to execute every frame while mouse button is pressed over an entity.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_WhileMouseHover">WhileMouseHover</a></td><td>
Callback to execute every frame while mouse is hovering over an entity, unless mouse button is down.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_WhileMouseHoverOrDown">WhileMouseHoverOrDown</a></td><td>
Callback to execute every frame while mouse is hovering over an entity, even if mouse button is down.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_UserInterface_WhileRightMouseDown">WhileRightMouseDown</a></td><td>
Callback to execute every frame while right mouse button is pressed over an entity.</td></tr></table>&nbsp;
<a href="#userinterface-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GeonBit_UI_UserInterface">UserInterface Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />