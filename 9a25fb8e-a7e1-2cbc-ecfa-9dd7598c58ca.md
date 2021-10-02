# VerticalScrollbar Methods
 

The <a href="878c61cd-8039-80c3-6749-8e5bf1c3ef20">VerticalScrollbar</a> type exposes the following members.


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
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="3030ecf3-e428-e598-d901-59919f027b07">DoAfterUpdate</a></td><td>
Called every frame after update. Scrollbar override this function to handle wheel scroll while pointing on parent entity - we still want to capture that.
 (Overrides <a href="6ca8d633-39c5-0c52-711a-c925356e49ca">Entity.DoAfterUpdate()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="f4b569d9-9629-64b1-e64a-cb4701675d75">DoBeforeUpdate</a></td><td>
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
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="e8af89ec-5e99-2686-a759-f35bc26feb15">DoOnMouseReleased</a></td><td>
Handle mouse down event. The Scrollbar entity override this function to handle sliding mark up and down, instead of left-right.
 (Overrides <a href="b23396ad-fcbd-9af2-c759-8b904a76d38c">Entity.DoOnMouseReleased()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="fc6a2b17-3f51-e8c4-a315-5c61f442ff08">DoOnMouseWheelScroll</a></td><td>
Handle when mouse wheel scroll and this entity is the active entity. Note: Scrollbar entity override this function to change scrollbar value based on wheel scroll, which is inverted.
 (Overrides <a href="4ae5a10a-33b5-aa61-8682-5dcc384a64d5">Slider.DoOnMouseWheelScroll()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="ec053cc6-77c9-5a7a-1253-f12c6a6602cf">DoOnStartDrag</a></td><td>
Handle start dragging event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="db80605e-4216-59c6-bc8f-f5cd4c117839">DoOnStopDrag</a></td><td>
Handle end dragging event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="206daa98-769f-9ec0-9a81-1a3c58dc04bb">DoOnValueChange</a></td><td>
Handle value change event (for entities with value).
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="091c2801-448e-1d05-facc-741fc875fa40">DoOnVisibilityChange</a></td><td>
Called every time the visibility property of this entity changes.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="c42bcf77-1953-e2ba-d305-228284f10fc6">DoWhileDragging</a></td><td>
Handle the while-dragging event.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="67d16756-49b6-68ec-427f-44f766dd19a7">DoWhileMouseDown</a></td><td>
Handle while mouse is down event. The Scrollbar entity override this function to handle sliding mark up and down, instead of left-right.
 (Overrides <a href="0cb320fa-815f-35da-5a35-7831e48c7bc1">Slider.DoWhileMouseDown()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="9f598be5-7ee8-57e9-9ae5-a646ceb283f8">DoWhileMouseHover</a></td><td>
Handle mouse hover event, called every frame while hover.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="6323ad65-9d07-edf5-f650-fe9f48208e74">DoWhileMouseHoverOrDown</a></td><td>
Handle mouse hover or down event, called every frame while hover.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="45d29cad-3653-0399-13e4-55d63a790734">Draw</a></td><td>
Draw this entity and its children.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="bf393ce7-3d77-e8d3-7990-abb7c490c65e">DrawChildren</a></td><td>
Draw all children.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="c6fcf76b-f975-eb13-f74a-50f0df042b32">DrawDebugStuff</a></td><td>
Draw debug stuff for this entity.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="bb5216a2-e940-7863-fbd5-3968bf177817">DrawEntity</a></td><td>
Draw the entity.
 (Overrides <a href="f01db783-6425-5d28-91b4-fe902bbf2d59">Slider.DrawEntity(SpriteBatch, DrawPhase)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="add85377-14be-6dd1-8d1b-d155a6483454">DrawEntityOutline</a></td><td>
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
Get the size of a single step.
 (Inherited from <a href="a8bddb07-d2d0-2ac1-3c7d-33d9c1a2ac8d">Slider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="85fbabb8-0f69-c56e-7c55-6349e8bec7fa">GetStyleProperty</a></td><td>
Return stylesheet property for a given state.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="75ecd0a5-6e0a-5a5c-c7f3-9fc51c2159e8">GetValueAsPercent</a></td><td>
Return current value as a percent between min and max.
 (Inherited from <a href="a8bddb07-d2d0-2ac1-3c7d-33d9c1a2ac8d">Slider</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="66d59a1d-39ff-ad55-b96e-9fa76b6780d1">InitAfterDeserialize</a></td><td>
Special init after deserializing entity from file.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d3007ae1-8d32-cbdb-f57c-0d901097b243">IsDeepChildOf</a></td><td>
Check if this entity is a descendant of another entity. This goes up all the way to root.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3cff59b1-eac6-d6d7-eec4-b31275798079">IsDisabled</a></td><td>
Return if this entity is currently disabled, due to self or one of the parents / grandparents being disabled.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="0a9dbfaf-c7c3-c526-7100-96f2dc573687">IsLocked</a></td><td>
Return if this entity is currently locked, due to self or one of the parents / grandparents being locked.
 (Inherited from <a href="aeb56362-6259-4117-cdca-372233103eca">Entity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="82d74454-a1ed-7ad7-fcd7-932a7396de61">IsNaturallyInteractable</a></td><td>
Is the slider a natrually-interactable entity.
 (Inherited from <a href="a8bddb07-d2d0-2ac1-3c7d-33d9c1a2ac8d">Slider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7f882593-0e19-d254-e557-480a5accd733">IsTouching</a></td><td>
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
Normalize value to fit slider range and be multiply of steps size.
 (Inherited from <a href="a8bddb07-d2d0-2ac1-3c7d-33d9c1a2ac8d">Slider</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="2920bd2a-c2e9-d302-1ac0-2a3b769610a8">OnAfterDraw</a></td><td>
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
<a href="#verticalscrollbar-methods">Back to Top</a>

## See Also


#### Reference
<a href="878c61cd-8039-80c3-6749-8e5bf1c3ef20">VerticalScrollbar Class</a><br /><a href="2d12f21f-7a4f-350a-efdd-0491767c34c8">GeonBit.UI.Entities Namespace</a><br />