# Slider Class
 

Slider entity looks like a horizontal scrollbar that the user can drag left and right to select a numeric value from range.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="aeb56362-6259-4117-cdca-372233103eca">GeonBit.UI.Entities.Entity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GeonBit.UI.Entities.Slider<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="cfd69e48-b331-290e-1a10-3dc399a064c9">GeonBit.UI.Entities.ProgressBar</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="878c61cd-8039-80c3-6749-8e5bf1c3ef20">GeonBit.UI.Entities.VerticalScrollbar</a><br />
**Namespace:**&nbsp;<a href="2d12f21f-7a4f-350a-efdd-0491767c34c8">GeonBit.UI.Entities</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class Slider : Entity
```

The Slider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c91163fe-0bb5-e722-7c0e-1a187d7c7715">Slider()</a></td><td>
Create default slider.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="63c11b65-50c3-3710-1422-6ce96c75858e">Slider(UInt32, UInt32, SliderSkin, Anchor, Nullable(Vector2))</a></td><td>
Create slider with default size.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="0a2bb045-9f39-ac94-7815-d9c750f9cde7">Slider(UInt32, UInt32, Vector2, SliderSkin, Anchor, Nullable(Vector2))</a></td><td>
Create the slider.</td></tr></table>&nbsp;
<a href="#slider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="518adfc5-6153-3632-39af-7c002372df51">_scaledOffset</a></td><td>
Get offset with current UI scale applied.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="22820747-77f1-2a38-6c30-8771ef46e86a">_scaledPadding</a></td><td>
Get offset with current UI scale applied.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="c436b092-fb67-62ab-aa1d-2c789ae58cf8">_scaledSize</a></td><td>
Get size with current UI scale applied. Note: doesn't effect relative sizes with values from 0.0 to 1.0.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="e0477b24-1398-2a9e-8e05-615107d16a36">_scaledSpaceAfter</a></td><td>
Get extra space after with current UI scale applied.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="762ff623-a137-4435-c28d-b24abb738a17">_scaledSpaceBefore</a></td><td>
Get extra space before with current UI scale applied.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9b9f2c63-1673-496f-a42b-ff9c31f0d813">Anchor</a></td><td>
Set / get anchor.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7cc2bb94-dbd1-7a12-2a85-756f2ba4e388">Background</a></td><td>
Optional background entity that will not respond to events and will always be rendered right behind this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="babc8b18-f12f-1091-d4bf-a7d4eea24a44">Children</a></td><td>
Get / set children list.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="9815bd76-8a7c-029c-d635-2d006c3da69a">DebugDraw</a></td><td>
If true, will add debug drawing to UI system to show offsets, margin, etc.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="1d8dd21a-0c04-b40e-fc85-076ca3d199f7">Draggable</a></td><td>
Is the entity draggable (eg can a user grab it and drag it around).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="bb5ae50a-af57-bb3e-3ca1-190cdd2e39a8">EntityDefaultSize</a></td><td>
Return the default size for this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="2a1e2a12-fbd1-3a96-dfb6-c5216d7ef225">FillColor</a></td><td>
Entity fill color - this is just a sugarcoat to access the default fill color style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="514fae43-fbe3-25c2-d03b-e2cc13d40399">GlobalScale</a></td><td>
Get the active user interface global scale.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="db3dd221-1261-54b5-38f0-560e6e7229e3">InternalDestRect</a></td><td>
Get internal destination rect.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="8bcfed1f-557c-f4e1-3619-86f53558cbd1">IsDirty</a></td><td>
Get if this entity needs to recalculate destination rect.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="0530fe1f-507d-3472-047c-da798ee26118">IsFocused</a></td><td>
Does this entity or one of its children currently focused?
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="fb2945f9-5a05-a310-5d1c-aaff0e53491f">IsMouseDown</a></td><td>
Return if the mouse is currently pressing on this entity (eg over it and left mouse button is down).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="6256ca4b-77a6-3f02-1aa8-5d05055a5574">IsMouseOver</a></td><td>
Return if the mouse is currently over this entity (regardless of whether or not mouse button is down).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="a88c0001-3dff-35a4-2b67-cdc8ccfe4d2d">KeyboardInput</a></td><td>
Get keyboard input provider.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ef134af0-5b98-cffd-aae6-271987c28464">Max</a></td><td>
Slider max value (inclusive).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7f0e5eb7-d657-5f59-d434-9eb7b97ad1e6">MaxSize</a></td><td>
If defined, will limit the maximum size of this entity when calculating size. This is especially useful for entities with size that depends on their parent entity size, for example if you define an entity to take 20% of its parent space but can't be more than 200 pixels width.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="35e5a58e-62c0-a826-f24b-19c8a3092f80">Min</a></td><td>
Slider min value (inclusive).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="075eb33b-8681-d7bb-2f0a-c92dd9723e0e">MinSize</a></td><td>
If defined, will limit the minimum size of this entity when calculating size. This is especially useful for entities with size that depends on their parent entity size, for example if you define an entity to take 20% of its parent space but can't be less than 200 pixels width.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="a45fbb65-9264-a418-b239-eccf3841aa9e">MouseInput</a></td><td>
Get mouse input provider.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="72572ad1-bbef-e4c4-fb98-ad894a29793f">Offset</a></td><td>
Set / get offset.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="3f17c019-06f1-70d6-f238-f7a3f4f30c9d">Opacity</a></td><td>
Entity fill color opacity - this is just a sugarcoat to access the default fill color alpha style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9354bdd6-be1d-a391-8a4a-69ffcb38f730">OutlineColor</a></td><td>
Entity outline color - this is just a sugarcoat to access the default outline color style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ebb315d8-5c6f-ae20-ee5d-0e46dc64a136">OutlineOpacity</a></td><td>
Entity outline color opacity - this is just a sugarcoat to access the default outline color alpha style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="c9abb17d-4154-8172-4f55-b0a9dff52c9f">OutlineWidth</a></td><td>
Entity outline width - this is just a sugarcoat to access the default outline color style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="39981336-d7b5-d8a2-0a34-473121f66e38">OverflowScrollVal</a></td><td>
Get overflow scrollbar value.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="887643ca-0bf2-9435-0fd8-111c177d75f4">Padding</a></td><td>
Entity padding - this is just a sugarcoat to access the default padding style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="8f0cc7a2-878d-3744-f014-5a882258a7dc">Parent</a></td><td>
Get the direct parent of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="a55f8685-a3dc-ed79-e977-65f60e6a1a9f">Priority</a></td><td>
Return entity priority in drawing order and event handling.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="d8578fb2-e16a-7bca-7c46-1609e46101db">RawStyleSheet</a></td><td>
Get / set raw stylesheet.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="3dc5e7aa-6f2e-ede5-0db3-5919a6f8da02">Scale</a></td><td>
Entity scale - this is just a sugarcoat to access the default scale style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="0a39d4a1-77c5-18b6-bc90-5107d9aabae7">ShadowColor</a></td><td>
Entity shadow color - this is just a sugarcoat to access the default shadow color style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="cd1ddd09-75d8-78af-d3dd-a5c46c4cc0d5">ShadowOffset</a></td><td>
Entity shadow offset - this is just a sugarcoat to access the default shadow offset style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9ebfed79-7d5c-c9a0-1e0b-8772af7c78fd">ShadowScale</a></td><td>
Entity shadow scale - this is just a sugarcoat to access the default shadow scale style property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="69b7c6cf-6a17-b580-7278-b1c38b113dab">Size</a></td><td>
Entity current size property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="36a0bfba-21b2-fb1a-b4e9-38febc1bbdbe">SliderSkin</a></td><td>
Get / set slider skin.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="1eb15f79-ce59-62da-07e8-fbefb28abe27">SpaceAfter</a></td><td>
Extra space (in pixels) to reserve *after* this entity when using Auto Anchors.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ce6d5524-d033-3292-f04b-45d5bb582c45">SpaceBefore</a></td><td>
Extra space (in pixels) to reserve *before* this entity when using Auto Anchors.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="5fc3192a-5ed5-fe97-e99e-aa520bf01f1f">State</a></td><td>
Current entity state (default / mouse hover / mouse down..).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="74d973cc-63cd-9fec-bd6f-de88781c0216">StepsCount</a></td><td>
How many steps (ticks) in slider range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="651ab620-a6ac-cf01-76f3-59d7193b675e">Value</a></td><td>
Current slider value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="2d9c51cf-2059-100d-f858-0d6ea83534d2">Visible</a></td><td>
Set / get visibility.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr></table>&nbsp;
<a href="#slider-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8d775f6a-5f5e-e0ce-4264-4c28890af85b">AddChild</a></td><td>
Add a child entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="900484b7-f51f-9741-9805-a108102e5221">AfterDrawChildren</a></td><td>
Called after drawing child entities of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="755998cd-42b4-8c2a-b85a-d6a0047d9ed1">AttachAnimator</a></td><td>
Add animator to this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="7ec56550-b667-facb-3ac2-953a01ba96d0">BeforeDrawChildren</a></td><td>
Called before drawing child entities of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="794ff286-b69d-47d1-2e0c-fe119549c1ad">BringToFront</a></td><td>
Bring this entity to be on front (inside its parent).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="cec34053-6370-e038-dac5-96657a2a7bbc">CalcActualSizeInPixels</a></td><td>
Takes a size value in vector, that can be in percents or units, and convert it to absolute size in pixels. For example, if given size is 0.5f this will calculate it to be half its parent size, as it should be.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2a1b949c-106a-e8ba-1007-f69603381f49">CalcDestRect</a></td><td>
Calculate and return the destination rectangle, eg the space this entity is rendered on.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="b7ff55a1-09a4-d96e-ec7d-cc34c5f61d56">CalcInternalRect</a></td><td>
Calculate and return the internal destination rectangle (note: this relay on the dest rect having a valid value first).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7af67072-1fa8-5a3b-4701-76d51dcc4ca3">ClearChildren</a></td><td>
Remove all children entities.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="6ca8d633-39c5-0c52-711a-c925356e49ca">DoAfterUpdate</a></td><td>
Called every frame after update.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="f4b569d9-9629-64b1-e64a-cb4701675d75">DoBeforeUpdate</a></td><td>
Called every frame before update.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="dade15b5-096e-f327-ce44-133a788ff45e">DoOnClick</a></td><td>
Handle mouse click event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="effa66ea-7e29-fe6e-aafd-b4428c60325a">DoOnFirstUpdate</a></td><td>
Call this function when the first update occures.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="767286f4-8115-e6a1-baf7-315d4ab46c84">DoOnFocusChange</a></td><td>
Called every time this entity is focused / unfocused.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="b5a6bf89-9c8b-1d26-ce91-072d512ac764">DoOnMouseDown</a></td><td>
Handle mouse down event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="371c32e8-69ea-95bc-f68a-327c0d11a0fb">DoOnMouseEnter</a></td><td>
Handle mouse enter event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="3799f6f1-008d-b132-0f14-e9150545355d">DoOnMouseLeave</a></td><td>
Handle mouse leave event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="b23396ad-fcbd-9af2-c759-8b904a76d38c">DoOnMouseReleased</a></td><td>
Handle mouse up event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="4ae5a10a-33b5-aa61-8682-5dcc384a64d5">DoOnMouseWheelScroll</a></td><td>
Handle when mouse wheel scroll and this entity is the active entity. Note: Slider entity override this function to change slider value based on wheel scroll.
 (Overrides <a href="313fc6d7-6605-fd8c-64ea-871f1feba9fe">Entity.DoOnMouseWheelScroll()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="ec053cc6-77c9-5a7a-1253-f12c6a6602cf">DoOnStartDrag</a></td><td>
Handle start dragging event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="db80605e-4216-59c6-bc8f-f5cd4c117839">DoOnStopDrag</a></td><td>
Handle end dragging event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="206daa98-769f-9ec0-9a81-1a3c58dc04bb">DoOnValueChange</a></td><td>
Handle value change event (for entities with value).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="091c2801-448e-1d05-facc-741fc875fa40">DoOnVisibilityChange</a></td><td>
Called every time the visibility property of this entity changes.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="c42bcf77-1953-e2ba-d305-228284f10fc6">DoWhileDragging</a></td><td>
Handle the while-dragging event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="0cb320fa-815f-35da-5a35-7831e48c7bc1">DoWhileMouseDown</a></td><td>
Called every frame while mouse button is down over this entity. The slider entity override this function to handle slider value change (eg slider mark dragging).
 (Overrides <a href="2502f505-1e26-995d-9a60-28f266452e0d">Entity.DoWhileMouseDown()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="9f598be5-7ee8-57e9-9ae5-a646ceb283f8">DoWhileMouseHover</a></td><td>
Handle mouse hover event, called every frame while hover.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="6323ad65-9d07-edf5-f650-fe9f48208e74">DoWhileMouseHoverOrDown</a></td><td>
Handle mouse hover or down event, called every frame while hover.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="45d29cad-3653-0399-13e4-55d63a790734">Draw</a></td><td>
Draw this entity and its children.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="bf393ce7-3d77-e8d3-7990-abb7c490c65e">DrawChildren</a></td><td>
Draw all children.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="c6fcf76b-f975-eb13-f74a-50f0df042b32">DrawDebugStuff</a></td><td>
Draw debug stuff for this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="f01db783-6425-5d28-91b4-fe902bbf2d59">DrawEntity</a></td><td>
Draw the entity.
 (Overrides <a href="f8c8b3f6-cdc1-f95f-15ad-71fbcf21329f">Entity.DrawEntity(SpriteBatch, DrawPhase)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="add85377-14be-6dd1-8d1b-d155a6483454">DrawEntityOutline</a></td><td>
Draw entity outline.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="61ad7b61-64af-716f-c5c3-67d741d3a3c6">DrawEntityShadow</a></td><td>
Draw entity shadow (if defined shadow).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4531b824-27ea-36d3-048a-7aa72ab7a45e">Find(T)(String, Boolean)</a></td><td>
Find and return first occurance of a child entity with a given identifier and specific type.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4e789c97-df21-282c-73b8-135448ba95cc">GetActiveStyle</a></td><td>
Return stylesheet property for current entity state (or default if undefined for state).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="1083fc85-9c13-99d8-cc0d-dfffcd55ecf8">GetActualDestRect</a></td><td>
Return actual destination rectangle. This can be override and implemented by things like Paragraph, where the actual destination rect is based on text content, font and word-wrap.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="c4c1aac7-cba1-e67a-77f7-fd27aea77ff8">GetDestRectForAutoAnchors</a></td><td>
Return the actual dest rect for auto-anchoring purposes. This is useful for things like DropDown, that when opened they take a larger part of the screen, but we don't want it to push down other entities.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="2335a267-5b85-26a6-b024-ddbdc5bbe672">GetMousePos</a></td><td>
Get current mouse position.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="840f84bc-3c7f-b94a-e643-7f6471d77fad">GetPreviousEntity</a></td><td>
Return the entity before this one in parent container, aka the next older sibling.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="aeccf6ce-2fbe-a232-a66d-03d5a3cbbbe2">GetRelativeOffset</a></td><td>
Return the relative offset, in pixels, from parent top-left corner.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="d6c1f4c0-804c-fd1e-744a-49c66a5664dc">GetSortedChildren</a></td><td>
Return children in a sorted list by priority.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="132fbe3c-36ac-ca45-9eeb-12476cc280ee">GetStepSize</a></td><td>
Get the size of a single step.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="85fbabb8-0f69-c56e-7c55-6349e8bec7fa">GetStyleProperty</a></td><td>
Return stylesheet property for a given state.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="75ecd0a5-6e0a-5a5c-c7f3-9fc51c2159e8">GetValueAsPercent</a></td><td>
Return current value as a percent between min and max.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="66d59a1d-39ff-ad55-b96e-9fa76b6780d1">InitAfterDeserialize</a></td><td>
Special init after deserializing entity from file.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d3007ae1-8d32-cbdb-f57c-0d901097b243">IsDeepChildOf</a></td><td>
Check if this entity is a descendant of another entity. This goes up all the way to root.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3cff59b1-eac6-d6d7-eec4-b31275798079">IsDisabled</a></td><td>
Return if this entity is currently disabled, due to self or one of the parents / grandparents being disabled.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="0a9dbfaf-c7c3-c526-7100-96f2dc573687">IsLocked</a></td><td>
Return if this entity is currently locked, due to self or one of the parents / grandparents being locked.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="82d74454-a1ed-7ad7-fcd7-932a7396de61">IsNaturallyInteractable</a></td><td>
Is the slider a natrually-interactable entity.
 (Overrides <a href="dd514a42-c928-fa44-b3c4-188c9891ff19">Entity.IsNaturallyInteractable()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7f882593-0e19-d254-e557-480a5accd733">IsTouching</a></td><td>
Test if a given point is inside entity's boundaries.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="316313d4-2131-5c46-07f9-84db198acd5f">IsVisible</a></td><td>
Return if this entity is currently visible, eg this and all its parents and grandparents are visible.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f2969b56-7a69-c255-7671-e032361cac59">IterateChildren</a></td><td>
Iterate over children and call 'callback' for every direct child of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="749b4840-a2cf-7bf5-7487-bf29f9505f73">MarkAsDirty</a></td><td>
Mark that this entity boundaries or style changed and it need to recalculate cached destination rect and other things.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="af247233-2511-8031-1741-0c55549bf21c">NormalizeValue</a></td><td>
Normalize value to fit slider range and be multiply of steps size.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="2920bd2a-c2e9-d302-1ac0-2a3b769610a8">OnAfterDraw</a></td><td>
Called every frame after drawing is done.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="a99dcaa9-a1f3-4c89-8986-030ee9adca7d">OnBeforeDraw</a></td><td>
Called every frame before drawing is done.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2d42fa48-e9ff-cac7-2439-d5005d6366b9">PropagateEventsTo</a></td><td>
Propagate all events trigger by this entity to a given other entity. For example, if "OnClick" will be called on this entity, it will trigger OnClick on 'other' as well.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c0c0332c-510f-7350-5e6c-bc8410251954">RemoveAnimator</a></td><td>
Remove animator from entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="dd33d1d1-d7bf-a996-2229-1094abcb1a93">RemoveChild</a></td><td>
Remove child entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="21e953e7-7b39-1f81-ba7a-0c76f6ea5803">RemoveFromParent</a></td><td>
Remove this entity from its parent.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="38a270eb-6816-47bd-5334-71eb14a56c09">SendToBack</a></td><td>
Push this entity to the back (inside its parent).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="92ee65cc-7058-66fc-2d3f-2850f7485a5d">SetAnchorAndOffset</a></td><td>
Set the position and anchor of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="763a5581-a2a0-93ee-9093-22d7b5456444">SetStyleProperty</a></td><td>
Set a stylesheet property.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4e8b8e6d-1e81-dd74-0daf-0c09ec07e0c1">ToEntitiesDictionary</a></td><td>
Create and return a dictionary of entities, where key is Identifier and value is the entity. This will include self + all children (and their children), and will only include entities that have Identifier property defined. Note: if multiple entities share the same identifier, the deepest entity in hirarchy will end up in dict.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="cd0780c0-8215-3495-c9ff-c4325c53b7d9">Update</a></td><td>
Called every frame to update entity state and call events.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="8152b085-3f2a-0267-10b0-8db49460c809">UpdateAnimators</a></td><td>
Update all animators attached to this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="3cd8dddf-546b-80b0-e995-3cb6de3342a2">UpdateChildren</a></td><td>
Called every frame to update the children of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="92281bd5-d883-b694-c1bc-6d61f842669e">UpdateDestinationRects</a></td><td>
Update dest rect and internal dest rect. This is called internally whenever a change is made to the entity or its parent.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="b6fa1419-19ba-04c0-289a-5c047f2c8391">UpdateDestinationRectsIfDirty</a></td><td>
Update dest rect and internal dest rect, but only if needed (eg if something changed since last update).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="630d79da-9953-56b2-4af6-bb5a968d6344">UpdateStyle</a></td><td>
Update the entire stylesheet from a different stylesheet.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr></table>&nbsp;
<a href="#slider-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="c4b71dab-e7c2-790d-c9dd-b74aba23125a">_anchor</a></td><td>
Anchor to position this entity based on (see Anchor enum for more info).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="6fb087fe-af8c-613a-e4bc-9143dfbe83a2">_children</a></td><td>
List of child elements.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="489beb8a-2084-fada-72fc-f485b3574fe9">_destRectInternal</a></td><td>
Currently calculated internal destination rect (eg the region this entity children are positioned in).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="0d741b3f-5bd5-4545-4d3b-464bdb91baea">_entityState</a></td><td>
Current entity state.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="c413743e-fb2d-03aa-f7dd-351485a6093d">_frameActualWidth</a></td><td>
Actual frame width in pixels (used internally).</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="ec5709d5-2481-dc12-8723-3ae188a67a12">_indexInParent</a></td><td>
Index inside parent.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="ece8af3c-3d88-2db7-82e0-86def87b3fbb">_isInteractable</a></td><td>
Is the entity currently interactable.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="1d6c2874-2779-2670-370b-c68ae28ce2cd">_isMouseOver</a></td><td>
Is mouse currently pointing on this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="813b58a1-b52a-375d-80dc-c601fb5672cd">_lastScrollVal</a></td><td>
Last known scroll value, when entities are inside scrollable panels.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="23b98f9e-afb4-9004-9ff4-8f50c4ff9ffb">_markWidth</a></td><td>
Actual mark width in pixels (used internally).</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="ed37496a-4d1c-756b-1363-b15ecb096bf3">_max</a></td><td>
Max slider value.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="44409a98-4204-7591-6dc1-5bcde797eb34">_min</a></td><td>
Min slider value.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="9c9bd2df-f819-0695-ec45-fb0915aae235">_offset</a></td><td>
Offset, in pixels, from the anchor position.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="eecdb861-d8a0-6c82-fd32-a6eaa68d10f1">_parent</a></td><td>
The direct parent of this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="43f4517e-3d41-18be-5b2b-5d72c20643a2">_size</a></td><td>
Entity size (in pixels). Value of 0 will take parent's full size. -1 will take defaults.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="61355014-6dac-b817-ceef-3abe70e71804">_stepsCount</a></td><td>
How many steps (ticks) are in range.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="afcfe78a-2e52-3114-597a-28c610276810">_value</a></td><td>
Current value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="c0f112b0-d185-7197-6a2d-9752db28e536">AfterDraw</a></td><td>
Callback to execute every frame after this entity is rendered.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="d2fbaacf-e4cd-05e9-b087-fd373fd8543a">AfterUpdate</a></td><td>
Callback to execute every frame after this entity updates.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="362f8174-bd23-a01c-d6fb-958ff772a43a">AttachedData</a></td><td>
Optional data you can attach to this entity and retrieve later (for example when handling events).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="10ffa564-1cc1-d08d-c240-0ec5a28c0aeb">BeforeDraw</a></td><td>
Callback to execute every frame before this entity is rendered.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="0833a267-c9cf-3aa2-15fa-b9e59f362191">BeforeUpdate</a></td><td>
Callback to execute every frame before this entity updates.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="69a950e5-2be8-0669-6f2f-ac3135bf80a7">ClickThrough</a></td><td>
If this boolean is true, events will just "go through" this entity to its children or entities behind it. This bool comes to solve conditions where you have two panels without skin that hide each other but you want users to be able to click on the bottom panel through the upper panel, provided it doesn't hit any of the first panel's children.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="471683c2-a704-b14e-0a2d-7b0eacf8f940">DefaultStyle</a></td><td>
Default styling for the slider itself. Note: loaded from UI theme xml file.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="8faf3513-1f00-2427-de65-e1e15a8df038">DoEventsIfDirectParentIsLocked</a></td><td>
If this set to true, this entity will still react to events if its direct parent is locked. This setting is mostly for scrollbars etc, that even if parent is locked should still be scrollable.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="280f0265-924c-b5a0-95a2-fccaad378345">Enabled</a></td><td>
Is the entity currently enabled? If false, will not be interactive and be rendered with a greyscale effect.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="ae9b7d5c-aff3-4ec3-b875-2d9587a54f6d">ExtraMargin</a></td><td>
Adds extra space outside the dest rect for collision detection. In other words, if extra margin is set to 10 and the user points with its mouse 5 pixels above this entity, it would still think the user points on the entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="a44bc1d8-3bb4-3066-54b5-3212556fc869">Identifier</a></td><td>
Optional identifier you can attach to entities so you can later search and retrieve by.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="70d7212c-6f80-b3dc-dfec-4020cc101dba">InheritParentState</a></td><td>
If true, this entity will always inherit its parent state. This is useful for stuff like a paragraph that's attached to a button etc. NOTE!!! entities that inherit parent state will not trigger any events either.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="5afa8735-71b8-4071-9ff3-926edec3010b">LimitDraggingToParentBoundaries</a></td><td>
If true, users will not be able to drag this entity outside its parent boundaries.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="4e0314f2-4282-2619-6079-90be70de7073">Locked</a></td><td>
If true, this entity and its children will not respond to events (but will be drawn normally, unlike when disabled).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="5c27f876-f141-ba0b-7236-9f7284dc8233">OnClick</a></td><td>
Callback to execute when user clicks on this entity (eg release mouse over it).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="20d221de-5702-a852-777f-00b45e5e5fc9">OnFocusChange</a></td><td>
Callback to execute every time this entity focus / unfocus.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="9ae2d439-9280-574e-2fbd-148d466454d1">OnMouseDown</a></td><td>
Callback to execute when mouse button is pressed over this entity (called once when button is pressed).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="0ddb9e66-ecfe-3741-bbd1-9a02d1eefc7c">OnMouseEnter</a></td><td>
Callback to execute when mouse start hovering over this entity (eg enters its region).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="1e8d8207-f285-76f9-f029-0298270333de">OnMouseLeave</a></td><td>
Callback to execute when mouse stop hovering over this entity (eg leaves its region).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="5a12a329-f85d-d2c1-9ee8-e0764605edad">OnMouseReleased</a></td><td>
Callback to execute when mouse button is released over this entity (called once when button is released).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="7c5ae9ad-ede9-b203-6e31-6261c541e159">OnMouseWheelScroll</a></td><td>
Callback to execute when mouse wheel scrolls and this entity is the active entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="0eed6d55-9339-787a-4d7a-350e8b89e347">OnRightClick</a></td><td>
Callback to execute when user clicks on this entity with right mouse button (eg release mouse over it).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="b3b8e146-2822-0ecc-4f85-0d2e222c66a2">OnRightMouseDown</a></td><td>
Callback to execute when right mouse button is pressed over this entity (called once when button is pressed).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="64afa377-88ef-e611-ee47-9d29e40ef9c0">OnStartDrag</a></td><td>
Called when entity starts getting dragged (only if draggable).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="7cbb0d51-3923-3b0f-140c-d9f459aef40d">OnStopDrag</a></td><td>
Called when entity stop getting dragged (only if draggable).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="7db4e375-ac4d-183a-359c-d9179fe6c60c">OnValueChange</a></td><td>
Callback to execute when entity value changes (relevant only for entities with value).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="40187faf-84ec-8dd9-8f4b-a66704b1f2da">OnVisiblityChange</a></td><td>
Callback to execute every time the visibility of this entity changes (also invokes when parent becomes invisible / visible again).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="3d07b928-7a2f-d626-d648-edb48d02121b">PriorityBonus</a></td><td>
Optional extra drawing priority, to bring certain objects before others.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="c2d00cea-4708-88d1-758f-20c8763ede69">PromiscuousClicksMode</a></td><td>
If in promiscuous mode, mouse button is pressed *outside* the entity and then released on the entity, click event will be fired. If false, in order to fire click event the mouse button must be pressed AND released over this entity (but can travel outside while being held down, as long as its released inside). Note: Windows default behavior is non promiscuous mode.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="2b7e9aba-251b-3a1a-c533-262f346c3e96">ToolTipText</a></td><td>
Optional tooltip text to show if the user points on this entity for long enough.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="a07a51b4-62a4-7949-bc7b-03baedc3bb47">UseActualSizeForCollision</a></td><td>
If true (default), will use the actual object size for collision detection. If false, will use the size property. This is useful for paragraphs, for example, where the actual width is based on text content and can vary and be totally different than the size set in the constructor.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="2d4b1f78-5557-ad72-5ad4-68112e553882">WhileDragging</a></td><td>
Called every frame while the entity is being dragged.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="4ffa18b5-4cad-b137-d297-07dd671f8a31">WhileMouseDown</a></td><td>
Callback to execute every frame while mouse button is pressed over the entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="63b4d33f-73f1-4361-1201-f6880c7092f6">WhileMouseHover</a></td><td>
Callback to execute every frame while mouse is hovering over the entity (not called while mouse button is down).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="37ec24de-58be-0766-44fd-aa1f5224ec39">WhileMouseHoverOrDown</a></td><td>
Callback to execute every frame while mouse is hovering over the entity, even if mouse is down.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="908a85ab-0a3f-ae00-646e-baf77ab8f5c5">WhileRightMouseDown</a></td><td>
Callback to execute every frame while right mouse button is pressed over the entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr></table>&nbsp;
<a href="#slider-class">Back to Top</a>

## See Also


#### Reference
<a href="2d12f21f-7a4f-350a-efdd-0491767c34c8">GeonBit.UI.Entities Namespace</a><br />