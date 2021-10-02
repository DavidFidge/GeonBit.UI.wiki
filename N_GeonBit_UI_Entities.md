# GeonBit.UI.Entities Namespace
 

GeonBit.UI.Entities contains all the UI elements you can create and use in your layouts.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Button">Button</a></td><td>
A clickable button with label on it.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_CheckBox">CheckBox</a></td><td>
A checkbox entity, eg a label with a square you can mark as checked or uncheck. Holds a boolean value.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_ColoredRectangle">ColoredRectangle</a></td><td>
A colored rectangle with outline.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_DropDown">DropDown</a></td><td>
DropDown is just like a list, but it only shows the currently selected value unless clicked on (the list is only revealed while interacted with).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Entity">Entity</a></td><td>
Basic UI entity. All entities inherit from this class and share this API.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Header">Header</a></td><td>
Header entity is a subclass of Paragraph. Basically its the same, but with a different default styling, and serves as a sugarcoat to quickly create headers for menues.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_HorizontalLine">HorizontalLine</a></td><td>
An horizontal line, used to separate between different sections of a panel or to emphasize headers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Icon">Icon</a></td><td>
A simple UI icon. Comes we a selection of pre-defined icons to use + optional inventory-like background.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Image">Image</a></td><td>
A renderable image (draw custom texture on UI entities).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Label">Label</a></td><td>
Label entity is a subclass of Paragraph. Basically its the same, but with a different default styling, and serves as a sugarcoat to quickly create labels for widgets.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_LineSpace">LineSpace</a></td><td>
A line space is just a spacer for Auto-Anchored entities, eg a method to create artificial distance between rows.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Panel">Panel</a></td><td>
A graphical panel or form you can create and add entities to. Used to group together entities with common logic.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_PanelBase">PanelBase</a></td><td>
A graphical panel or form you can create and add entities to. Used to group together entities with common logic.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_PanelTabs">PanelTabs</a></td><td>
A graphical panel or form you can create and add entities to. Used to group together entities with common logic.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Paragraph">Paragraph</a></td><td>
Paragraph is a renderable text. It can be multiline, wrap words, have outline, etc.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_ProgressBar">ProgressBar</a></td><td>
A sub-class of the slider entity, with graphics more fitting for a progress bar or things like hp bar etc. Behaves the same as a slider, if you want it to be for display only (and not changeable by user), simple set Locked = true.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_RadioButton">RadioButton</a></td><td>
A Radio Button entity is like a checkbox (label with a box next to it that can be checked / unchecked) with the exception that whenever a radio button is checked, all its siblings are unchecked automatically.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_RichParagraph">RichParagraph</a></td><td>
Multicolor Paragraph is a paragraph that supports in-text color tags that changes the fill color of the text.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_RootPanel">RootPanel</a></td><td>
A special panel used as the root panel that covers the entire screen. This panel is used internally to serve as the constant root entity in the entities tree.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_SelectList">SelectList</a></td><td>
List of items (strings) user can scroll and pick from.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_Slider">Slider</a></td><td>
Slider entity looks like a horizontal scrollbar that the user can drag left and right to select a numeric value from range.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_StyleSheet">StyleSheet</a></td><td>
Set of style properties for different entity states. For example, stylesheet can define that when mouse hover over a paragraph, its text turns red.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TabData">TabData</a></td><td>
Contains the button and panel of a single tab in the PanelTabs.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextInput">TextInput</a></td><td>
A textbox that allow users to put in free text.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_VerticalScrollbar">VerticalScrollbar</a></td><td>
Used internally as a scrollbar for lists, text boxes, etc..</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_GeonBit_UI_Entities_RichParagraphStyleInstruction">RichParagraphStyleInstruction</a></td><td>
Hold style changes instructions for rich paragraphs.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GeonBit_UI_Entities_RichParagraph_PerCharacterManipulationFunc">RichParagraph.PerCharacterManipulationFunc</a></td><td>
A function to add per-character manipulation, used for advanced animations.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_Anchor">Anchor</a></td><td>
An Anchor is a pre-defined position in parent entity that we use to position a child. For eample, we can use anchors to position an entity at the bottom-center point of its parent. Note: anchor affect both the position relative to parent and also the offset origin point of the entity.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_ButtonSkin">ButtonSkin</a></td><td>
Button skins.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_DrawPhase">DrawPhase</a></td><td>
Different draw phases of the entity.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_EntityState">EntityState</a></td><td>
Possible entity states and interactions with user.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_FontStyle">FontStyle</a></td><td>
Font styles.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_IconType">IconType</a></td><td>
Pre-defined icons you can use.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_ImageDrawMode">ImageDrawMode</a></td><td>
Image drawing modes, eg how to draw the image and fill the destination rectangle with its texture.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_PanelOverflowBehavior">PanelOverflowBehavior</a></td><td>
How to treat entities that overflow panel boundaries.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_PanelSkin">PanelSkin</a></td><td>
Different panel textures you can use.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GeonBit_UI_Entities_SliderSkin">SliderSkin</a></td><td>
Different sliders skins (textures).</td></tr></table>&nbsp;
