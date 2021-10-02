# FloatUpDownAnimator Class
 

An animator that makes an entity float up and down. Note: this animator override the SpaceBefore and SpaceAfter properties.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_GeonBit_UI_Animators_IAnimator">GeonBit.UI.Animators.IAnimator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GeonBit.UI.Animators.FloatUpDownAnimator<br />
**Namespace:**&nbsp;<a href="N_GeonBit_UI_Animators">GeonBit.UI.Animators</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public class FloatUpDownAnimator : IAnimator
```

The FloatUpDownAnimator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_FloatUpDownAnimator__ctor">FloatUpDownAnimator</a></td><td>
Initializes a new instance of the FloatUpDownAnimator class</td></tr></table>&nbsp;
<a href="#floatupdownanimator-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_FloatUpDownAnimator_Duration">Duration</a></td><td>
If set, represent number of seconds for this animator to run. When reach 0, will stop animation (and begin slowing down gradually until reaching 0).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_FloatUpDownAnimator_IsDone">IsDone</a></td><td>
Did this animator finish?
 (Overrides <a href="P_GeonBit_UI_Animators_IAnimator_IsDone">IAnimator.IsDone</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_IAnimator_ShouldRemoveWhenDone">ShouldRemoveWhenDone</a></td><td>
Should remove this animator when done?
 (Inherited from <a href="T_GeonBit_UI_Animators_IAnimator">IAnimator</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_IAnimator_TargetEntity">TargetEntity</a></td><td>
Target entity this animator operates on.
 (Inherited from <a href="T_GeonBit_UI_Animators_IAnimator">IAnimator</a>.)</td></tr></table>&nbsp;
<a href="#floatupdownanimator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_CheckEntityCompatibility">CheckEntityCompatibility</a></td><td>
Return if an entity type is compatible with this animator.
 (Inherited from <a href="T_GeonBit_UI_Animators_IAnimator">IAnimator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_OnAttached">OnAttached</a></td><td>
Called after attached to an entity.
 (Inherited from <a href="T_GeonBit_UI_Animators_IAnimator">IAnimator</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_OnDetach">OnDetach</a></td><td>
Called right before detached from an entity.
 (Inherited from <a href="T_GeonBit_UI_Animators_IAnimator">IAnimator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_FloatUpDownAnimator_Reset">Reset</a></td><td>
Reset animation.
 (Overrides <a href="M_GeonBit_UI_Animators_IAnimator_Reset">IAnimator.Reset()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_FloatUpDownAnimator_Update">Update</a></td><td>
Do animation.
 (Overrides <a href="M_GeonBit_UI_Animators_IAnimator_Update">IAnimator.Update()</a>.)</td></tr></table>&nbsp;
<a href="#floatupdownanimator-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Animators_IAnimator_Enabled">Enabled</a></td><td>
Is this animator currently running?
 (Inherited from <a href="T_GeonBit_UI_Animators_IAnimator">IAnimator</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Animators_FloatUpDownAnimator_FloatingDistance">FloatingDistance</a></td><td>
How much the entity moves up and down.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Animators_FloatUpDownAnimator_SpeedFactor">SpeedFactor</a></td><td>
Floating animation speed.</td></tr></table>&nbsp;
<a href="#floatupdownanimator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI_Animators">GeonBit.UI.Animators Namespace</a><br />