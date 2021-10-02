# IKeyboardInput Interface
 

Define the interface GeonBit.UI uses to get keyboard and typing input from users.

**Namespace:**&nbsp;<a href="N_GeonBit_UI">GeonBit.UI</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public interface IKeyboardInput
```

The IKeyboardInput type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IKeyboardInput_GetTextInput">GetTextInput</a></td><td>
Get textual input from keyboard. If user enter keys it will push them into string, if delete or backspace will remove chars, etc. This also handles keyboard cooldown, to make it feel like windows-input.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_IKeyboardInput_Update">Update</a></td><td>
Update input (called every frame).</td></tr></table>&nbsp;
<a href="#ikeyboardinput-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI">GeonBit.UI Namespace</a><br />