# UserInterface Class
 

Main GeonBit.UI class that manage and draw all the UI entities. This is the main manager you use to update, draw, and add entities to.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;GeonBit.UI.UserInterface<br />
**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public class UserInterface : IDisposable
```

The UserInterface type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface__ctor">UserInterface</a></td><td>
Create the user interface instance.</td></tr></table>&nbsp;
<a href="#userinterface-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_UserInterface_CurrGameTime">CurrGameTime</a></td><td>
Get current game time value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_UserInterface_GlobalScale">GlobalScale</a></td><td>
Scale the entire UI and all the entities in it. This is useful for smaller device screens.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_UserInterface_RenderTarget">RenderTarget</a></td><td>
Get the main render target all the UI draws on.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_UserInterface_Root">Root</a></td><td>
Get the root entity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_UserInterface_TargetEntity">TargetEntity</a></td><td>
The current target entity, eg what cursor points on. Can be null if cursor don't point on any entity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_UserInterface_UseRenderTarget">UseRenderTarget</a></td><td>
If true, will draw the UI on a render target before drawing on screen. This mode is required for some of the features.</td></tr></table>&nbsp;
<a href="#userinterface-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_AddEntity">AddEntity</a></td><td>
Add an entity to screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Clear">Clear</a></td><td>
Remove all entities from screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Deserialize">Deserialize(Stream)</a></td><td>
Deserialize the whole UI from stream. Note: serialization have some limitation and things that will not be included in xml, like even handlers. Please read docs carefuly to know what to expect.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Deserialize_1">Deserialize(String)</a></td><td>
Deserialize the whole UI from filename. Note: serialization have some limitation and things that will not be included in xml, like even handlers. Please read docs carefuly to know what to expect.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Dispose">Dispose</a></td><td>
Dispose unmanaged resources of this user interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Draw">Draw</a></td><td>
Draw the UI. This function should be called from your Game 'Draw()' function. Note: if UseRenderTarget is true, this function should be called FIRST in your draw function. If UseRenderTarget is false, this function should be called LAST in your draw function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_DrawCursor">DrawCursor</a></td><td>
Draw the cursor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_DrawMainRenderTarget">DrawMainRenderTarget</a></td><td>
Finalize the draw frame and draw all the UI on screen. This function only works if we are in UseRenderTarget mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_UserInterface_Finalize">Finalize</a></td><td>
UserInterface destructor.
 (Overrides <a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank" rel="noopener noreferrer">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_GetTransformedCursorPos">GetTransformedCursorPos</a></td><td>
Get transformed cursoer position for collision detection. If have transform matrix and curser is included in render target, will transform cursor position too. If don't use transform matrix or drawing cursor outside, will not transform cursor position.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_UserInterface_GetXmlSerializer">GetXmlSerializer</a></td><td>
Get xml serializer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GeonBit_UI_UserInterface_Initialize">Initialize(ContentManager, BuiltinThemes)</a></td><td>
Initialize UI manager (mostly load resources and set some defaults).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GeonBit_UI_UserInterface_Initialize_1">Initialize(ContentManager, String)</a></td><td>
Initialize UI manager (mostly load resources and set some defaults).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_RemoveEntity">RemoveEntity</a></td><td>
Remove an entity from screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Serialize">Serialize(Stream)</a></td><td>
Serialize the whole UI to stream. Note: serialization have some limitation and things that will not be included in xml, like even handlers. Please read docs carefuly to know what to expect.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Serialize_1">Serialize(String)</a></td><td>
Serialize the whole UI to filename. Note: serialization have some limitation and things that will not be included in xml, like even handlers. Please read docs carefuly to know what to expect.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_SetCursor">SetCursor(CursorType)</a></td><td>
Set cursor style.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_SetCursor_1">SetCursor(Texture2D, Int32, Nullable(Point))</a></td><td>
Set cursor graphics from a custom texture.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_UserInterface_Update">Update</a></td><td>
Update the UI manager. This function should be called from your Game 'Update()' function, as early as possible (eg before you update your game state).</td></tr></table>&nbsp;
<a href="#userinterface-class">Back to Top</a>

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
<a href="#userinterface-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />