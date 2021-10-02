# GeonBit.UI.Entities.TextValidators Namespace
 

GeonBit.UI.Entities.TextValidators contains different text validators and processors you can attach to TextInput entities.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextValidators_ITextValidator">ITextValidator</a></td><td>
A class that validates text input to make sure its valid. These classes can be added to any TextInput to limit the type of input the user can enter. Note: this cannot be an interface due to serialization.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextValidators_OnlySingleSpaces">OnlySingleSpaces</a></td><td>
Make sure input don't contain double spaces or tabs.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextValidators_SlugValidator">SlugValidator</a></td><td>
Make sure input contains only letters, numbers, underscores or hyphens (and optionally spaces).</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextValidators_TextValidatorEnglishCharsOnly">TextValidatorEnglishCharsOnly</a></td><td>
Make sure input contains only english characters.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextValidators_TextValidatorMakeTitle">TextValidatorMakeTitle</a></td><td>
Make sure input is always title, eg starts with a capital letter followed by lowercase.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GeonBit_UI_Entities_TextValidators_TextValidatorNumbersOnly">TextValidatorNumbersOnly</a></td><td>
Make sure input is numeric and optionally validate min / max values.</td></tr></table>&nbsp;
