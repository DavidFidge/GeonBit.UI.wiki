# UserInterface Methods
 

The <a href="T_GeonBit_UI_UserInterface">UserInterface</a> type exposes the following members.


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
<a href="#userinterface-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GeonBit_UI_UserInterface">UserInterface Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />