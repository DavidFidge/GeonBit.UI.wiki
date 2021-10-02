# IAnimator Class
 

Animator that can animate different entities.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;GeonBit.UI.Animators.IAnimator<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GeonBit_UI_Animators_FadeOutAnimator">GeonBit.UI.Animators.FadeOutAnimator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GeonBit_UI_Animators_FloatUpDownAnimator">GeonBit.UI.Animators.FloatUpDownAnimator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GeonBit_UI_Animators_TextWaveAnimator">GeonBit.UI.Animators.TextWaveAnimator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GeonBit_UI_Animators_TypeWriterAnimator">GeonBit.UI.Animators.TypeWriterAnimator</a><br />
**Namespace:**&nbsp;<a href="N_GeonBit_UI_Animators">GeonBit.UI.Animators</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public abstract class IAnimator
```

The IAnimator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator__ctor">IAnimator</a></td><td>
Initializes a new instance of the IAnimator class</td></tr></table>&nbsp;
<a href="#ianimator-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_IAnimator_IsDone">IsDone</a></td><td>
Did this animator finish?</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_IAnimator_ShouldRemoveWhenDone">ShouldRemoveWhenDone</a></td><td>
Should remove this animator when done?</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GeonBit_UI_Animators_IAnimator_TargetEntity">TargetEntity</a></td><td>
Target entity this animator operates on.</td></tr></table>&nbsp;
<a href="#ianimator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_CheckEntityCompatibility">CheckEntityCompatibility</a></td><td>
Return if an entity type is compatible with this animator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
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
Called after attached to an entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_OnDetach">OnDetach</a></td><td>
Called right before detached from an entity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_Reset">Reset</a></td><td>
Reset animation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Animators_IAnimator_Update">Update</a></td><td>
Do animation.</td></tr></table>&nbsp;
<a href="#ianimator-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GeonBit_UI_Animators_IAnimator_Enabled">Enabled</a></td><td>
Is this animator currently running?</td></tr></table>&nbsp;
<a href="#ianimator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI_Animators">GeonBit.UI.Animators Namespace</a><br />