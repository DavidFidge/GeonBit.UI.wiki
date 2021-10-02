# GeonBit.UI Namespace
 

GeonBit.UI is part of the GeonBit project, and provide a simple yet extensive UI framework for MonoGame based projects. This is the main GeonBit.UI namespace. It contains the UserInterface manager and other important helpers.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="5e42db83-8419-0e7e-2641-b0ec118cd49e">DefaultInputProvider</a></td><td>
Implement Mouse Input and Keyboard Input for GeonBit.UI + provide some helpful utils you can use externally. This is the object we provide to GeonBit.UI by default, if no other input providers were set by user.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="e8062e85-10e2-99be-dcb4-4c26de6f6cde">DrawUtils</a></td><td>
Helper class with drawing-related functionality.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="394a071e-4fd1-4297-4890-3b79ebd81748">Resources</a></td><td>
A static class to init and store all UI resources (textures, effects, fonts, etc.)</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="76e31b6c-f26f-ec5c-b594-8d08dd2fd9b3">TexturesGetter(TEnum)</a></td><td>
A class to get texture with index and constant path part. Used internally.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="799449a0-48c3-80df-3460-5156eca55a25">UserInterface</a></td><td>
Main GeonBit.UI class that manage and draw all the UI entities. This is the main manager you use to update, draw, and add entities to.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="f4117a03-8b23-11cf-57ae-c0ef65d059d9">IKeyboardInput</a></td><td>
Define the interface GeonBit.UI uses to get keyboard and typing input from users.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="35904a6e-25c8-d949-7246-d0bdb52d84e9">IMouseInput</a></td><td>
Define the interface GeonBit.UI uses to get mouse or mouse-like input from users.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="8b9db392-d3aa-42f3-5651-3b0aa93a93bd">DefaultParagraphGenerator</a></td><td>
Callback to generate default paragraph type for internal entities.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="7ac2a7e0-0889-a718-0b8c-b083e32444d9">EventCallback</a></td><td>
A callback function you can register on entity events, like on-click, on-mouse-leave, etc.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="485e3b7f-fec3-19a7-9920-3c6d86a762b5">GenerateTooltipFunc</a></td><td>
A function used to generate tooltip entity. Used when the user points on an entity with a tooltip text and show present it.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="4e8cd720-c9d6-0ab0-e223-1d830b7698fe">BuiltinThemes</a></td><td>
Enum with all the built-in themes.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="21926668-9704-96b4-949f-80e6f8436b2f">CursorType</a></td><td>
Curser styles / types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="9e55f1e0-4f4e-d7b3-7e12-c80bd73a7f8d">MouseButton</a></td><td>
Mouse buttons.</td></tr></table>&nbsp;
