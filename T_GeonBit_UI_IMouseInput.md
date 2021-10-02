# IMouseInput Interface
 

Define the interface GeonBit.UI uses to get mouse or mouse-like input from users.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public interface IMouseInput
```

The IMouseInput type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_IMouseInput_MousePosition">MousePosition</a></td><td>
Get current mouse poisition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_IMouseInput_MousePositionDiff">MousePositionDiff</a></td><td>
Get mouse position change since last frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_IMouseInput_MouseWheel">MouseWheel</a></td><td>
Current mouse wheel value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_IMouseInput_MouseWheelChange">MouseWheelChange</a></td><td>
Mouse wheel change sign (eg 0, 1 or -1) since last frame.</td></tr></table>&nbsp;
<a href="#imouseinput-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_AnyMouseButtonClicked">AnyMouseButtonClicked</a></td><td>
Return if any of mouse buttons was clicked this frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_AnyMouseButtonDown">AnyMouseButtonDown</a></td><td>
Return if any of mouse buttons is down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_AnyMouseButtonPressed">AnyMouseButtonPressed</a></td><td>
Return if any mouse button was pressed in current frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_AnyMouseButtonReleased">AnyMouseButtonReleased</a></td><td>
Return if any mouse button was released this frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_MouseButtonClick">MouseButtonClick</a></td><td>
Check if a given mouse button was just clicked (eg released after being pressed down)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_MouseButtonDown">MouseButtonDown</a></td><td>
Check if a given mouse button is down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_MouseButtonPressed">MouseButtonPressed</a></td><td>
Check if a given mouse button was pressed in current frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_MouseButtonReleased">MouseButtonReleased</a></td><td>
Check if a given mouse button was released in current frame.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_TransformMousePosition">TransformMousePosition</a></td><td>
Calculate and return current cursor position transformed by a matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_Update">Update</a></td><td>
Update input (called every frame).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IMouseInput_UpdateMousePosition">UpdateMousePosition</a></td><td>
Move the cursor to be at the center of the screen.</td></tr></table>&nbsp;
<a href="#imouseinput-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />