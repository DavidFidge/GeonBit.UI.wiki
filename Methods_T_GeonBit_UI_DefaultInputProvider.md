# DefaultInputProvider Methods
 

The <a href="T_GeonBit_UI_DefaultInputProvider">DefaultInputProvider</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_AnyMouseButtonClicked">AnyMouseButtonClicked</a></td><td>
Return if any of mouse buttons was clicked this frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_AnyMouseButtonDown">AnyMouseButtonDown</a></td><td>
Return if any of mouse buttons is down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_AnyMouseButtonPressed">AnyMouseButtonPressed</a></td><td>
Return if any mouse button was pressed in current frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_AnyMouseButtonReleased">AnyMouseButtonReleased</a></td><td>
Return if any mouse button was released this frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_GetTextInput">GetTextInput</a></td><td>
Get textual input from keyboard. If user enter keys it will push them into string, if delete or backspace will remove chars, etc. This also handles keyboard cooldown, to make it feel like windows-input.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_IsKeyDown">IsKeyDown</a></td><td>
Check if a given keyboard key is down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_IsKeyReleased">IsKeyReleased</a></td><td>
Check if a given keyboard key was previously pressed down and now released in this frame.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_MouseButtonClick">MouseButtonClick</a></td><td>
Check if a given mouse button was just clicked (eg released after being pressed down)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_MouseButtonDown">MouseButtonDown</a></td><td>
Check if a given mouse button is down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_MouseButtonPressed">MouseButtonPressed</a></td><td>
Check if a given mouse button was pressed in current frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_MouseButtonReleased">MouseButtonReleased</a></td><td>
Check if a given mouse button was released in current frame.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_OnKeyPressed">OnKeyPressed</a></td><td>
Called every time a keyboard key is pressed (called once on the frame key was pressed).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_TransformMousePosition">TransformMousePosition</a></td><td>
Calculate and return current cursor position transformed by a matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_Update">Update</a></td><td>
Update current states. If used outside GeonBit.UI, this function should be called first thing inside your game 'Update()' function, and before you make any use of this class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_DefaultInputProvider_UpdateMousePosition">UpdateMousePosition</a></td><td>
Move the cursor to be at the center of the screen.</td></tr></table>&nbsp;
<a href="#defaultinputprovider-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GeonBit_UI_DefaultInputProvider">DefaultInputProvider Class</a><br /><a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />