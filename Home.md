# GeonBit.UI Namespace
 

GeonBit.UI is part of the GeonBit project, and provide a simple yet extensive UI framework for MonoGame based projects. This is the main GeonBit.UI namespace. It contains the UserInterface manager and other important helpers.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_DefaultInputProvider">DefaultInputProvider</a></td><td>
Implement Mouse Input and Keyboard Input for GeonBit.UI + provide some helpful utils you can use externally. This is the object we provide to GeonBit.UI by default, if no other input providers were set by user.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_DrawUtils">DrawUtils</a></td><td>
Helper class with drawing-related functionality.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Resources">Resources</a></td><td>
A static class to init and store all UI resources (textures, effects, fonts, etc.)</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_TexturesGetter_1">TexturesGetter(TEnum)</a></td><td>
A class to get texture with index and constant path part. Used internally.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_UserInterface">UserInterface</a></td><td>
Main GeonBit.UI class that manage and draw all the UI entities. This is the main manager you use to update, draw, and add entities to.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GeonBit_UI_IKeyboardInput">IKeyboardInput</a></td><td>
Define the interface GeonBit.UI uses to get keyboard and typing input from users.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GeonBit_UI_IMouseInput">IMouseInput</a></td><td>
Define the interface GeonBit.UI uses to get mouse or mouse-like input from users.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GeonBit_UI_DefaultParagraphGenerator">DefaultParagraphGenerator</a></td><td>
Callback to generate default paragraph type for internal entities.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GeonBit_UI_EventCallback">EventCallback</a></td><td>
A callback function you can register on entity events, like on-click, on-mouse-leave, etc.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GeonBit_UI_GenerateTooltipFunc">GenerateTooltipFunc</a></td><td>
A function used to generate tooltip entity. Used when the user points on an entity with a tooltip text and show present it.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_BuiltinThemes">BuiltinThemes</a></td><td>
Enum with all the built-in themes.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_CursorType">CursorType</a></td><td>
Curser styles / types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_MouseButton">MouseButton</a></td><td>
Mouse buttons.</td></tr></table>&nbsp;
