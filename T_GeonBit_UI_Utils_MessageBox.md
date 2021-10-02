# MessageBox Class
 

Helper class to generate message boxes and prompts.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;GeonBit.UI.Utils.MessageBox<br />
**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static class MessageBox
```

The MessageBox type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GeonBit_UI_Utils_MessageBox_IsMsgBoxOpened">IsMsgBoxOpened</a></td><td>
Get if there's a message box currently opened.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GeonBit_UI_Utils_MessageBox_OpenedMsgBoxesCount">OpenedMsgBoxesCount</a></td><td>
Count currently opened message boxes.</td></tr></table>&nbsp;
<a href="#messagebox-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GeonBit_UI_Utils_MessageBox_ShowMsgBox_1">ShowMsgBox(String, String, String, Nullable(Vector2), Entity[], Action)</a></td><td>
Show a message box with just "OK".</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GeonBit_UI_Utils_MessageBox_ShowMsgBox">ShowMsgBox(String, String, MessageBox.MsgBoxOption[], Entity[], Nullable(Vector2), Action, Entity)</a></td><td>
Show a message box with custom buttons and callbacks.</td></tr></table>&nbsp;
<a href="#messagebox-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Utils_MessageBox_BackgroundFaderColor">BackgroundFaderColor</a></td><td>
Will block and fade background with this color while messages are opened.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Utils_MessageBox_DefaultMsgBoxSize">DefaultMsgBoxSize</a></td><td>
Default size to use for message boxes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GeonBit_UI_Utils_MessageBox_DefaultOkButtonText">DefaultOkButtonText</a></td><td>
Default text for OK button.</td></tr></table>&nbsp;
<a href="#messagebox-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />