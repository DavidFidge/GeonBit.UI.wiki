# SerializableDictionary(*TKey*, *TValue*) Class
 

A plain dictionary that support XML serialization.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.Dictionary</a>(*TKey*, *TValue*)<br />&nbsp;&nbsp;&nbsp;&nbsp;GeonBit.UI.Utils.SerializableDictionary(TKey, TValue)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GeonBit_UI_Entities_StyleSheet">GeonBit.UI.Entities.StyleSheet</a><br />
**Namespace:**&nbsp;<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils</a><br />**Assembly:**&nbsp;GeonBit.UI (in GeonBit.UI.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, 
	IXmlSerializable

```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Dictionary key type.</dd><dt>TValue</dt><dd>Dictionary value type.</dd></dl>&nbsp;
The SerializableDictionary(TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Utils_SerializableDictionary_2__ctor">SerializableDictionary(TKey, TValue)</a></td><td>
Initializes a new instance of the SerializableDictionary(TKey, TValue) class</td></tr></table>&nbsp;
<a href="#serializabledictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.comparer#System_Collections_Generic_Dictionary_2_Comparer" target="_blank" rel="noopener noreferrer">Comparer</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1" target="_blank" rel="noopener noreferrer">IEqualityComparer(T)</a> that is used to determine equality of keys for the dictionary.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.count#System_Collections_Generic_Dictionary_2_Count" target="_blank" rel="noopener noreferrer">Count</a></td><td>
Gets the number of key/value pairs contained in the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.item#System_Collections_Generic_Dictionary_2_Item__0_" target="_blank" rel="noopener noreferrer">Item</a></td><td>
Gets or sets the value associated with the specified key.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.keys#System_Collections_Generic_Dictionary_2_Keys" target="_blank" rel="noopener noreferrer">Keys</a></td><td>
Gets a collection containing the keys in the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.values#System_Collections_Generic_Dictionary_2_Values" target="_blank" rel="noopener noreferrer">Values</a></td><td>
Gets a collection containing the values in the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr></table>&nbsp;
<a href="#serializabledictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.add#System_Collections_Generic_Dictionary_2_Add__0__1_" target="_blank" rel="noopener noreferrer">Add</a></td><td>
Adds the specified key and value to the dictionary.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.clear#System_Collections_Generic_Dictionary_2_Clear" target="_blank" rel="noopener noreferrer">Clear</a></td><td>
Removes all keys and values from the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.containskey#System_Collections_Generic_Dictionary_2_ContainsKey__0_" target="_blank" rel="noopener noreferrer">ContainsKey</a></td><td>
Determines whether the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a> contains the specified key.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.containsvalue#System_Collections_Generic_Dictionary_2_ContainsValue__1_" target="_blank" rel="noopener noreferrer">ContainsValue</a></td><td>
Determines whether the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a> contains a specific value.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.ensurecapacity#System_Collections_Generic_Dictionary_2_EnsureCapacity_System_Int32_" target="_blank" rel="noopener noreferrer">EnsureCapacity</a></td><td>
Ensures that the dictionary can hold up to a specified number of entries without any further expansion of its backing storage.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.getenumerator#System_Collections_Generic_Dictionary_2_GetEnumerator" target="_blank" rel="noopener noreferrer">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.getobjectdata#System_Collections_Generic_Dictionary_2_GetObjectData_System_Runtime_Serialization_SerializationInfo_System_Runtime_Serialization_StreamingContext_" target="_blank" rel="noopener noreferrer">GetObjectData</a></td><td>
Implements the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.serialization.iserializable" target="_blank" rel="noopener noreferrer">ISerializable</a> interface and returns the data needed to serialize the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a> instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Utils_SerializableDictionary_2_GetSchema">GetSchema</a></td><td>
Get schema.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.ondeserialization#System_Collections_Generic_Dictionary_2_OnDeserialization_System_Object_" target="_blank" rel="noopener noreferrer">OnDeserialization</a></td><td>
Implements the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.serialization.iserializable" target="_blank" rel="noopener noreferrer">ISerializable</a> interface and raises the deserialization event when the deserialization is complete.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Utils_SerializableDictionary_2_ReadXml">ReadXml</a></td><td>
Read XML.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.remove#System_Collections_Generic_Dictionary_2_Remove__0_" target="_blank" rel="noopener noreferrer">Remove(TKey)</a></td><td>
Removes the value with the specified key from the <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.remove#System_Collections_Generic_Dictionary_2_Remove__0__1__" target="_blank" rel="noopener noreferrer">Remove(TKey, TValue)</a></td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.trimexcess#System_Collections_Generic_Dictionary_2_TrimExcess" target="_blank" rel="noopener noreferrer">TrimExcess()</a></td><td>
Sets the capacity of this dictionary to what it would be if it had been originally initialized with all its entries.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.trimexcess#System_Collections_Generic_Dictionary_2_TrimExcess_System_Int32_" target="_blank" rel="noopener noreferrer">TrimExcess(Int32)</a></td><td>
Sets the capacity of this dictionary to hold up a specified number of entries without any further expansion of its backing storage.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.tryadd#System_Collections_Generic_Dictionary_2_TryAdd__0__1_" target="_blank" rel="noopener noreferrer">TryAdd</a></td><td>
Attempts to add the specified key and value to the dictionary.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2.trygetvalue#System_Collections_Generic_Dictionary_2_TryGetValue__0__1__" target="_blank" rel="noopener noreferrer">TryGetValue</a></td><td>
Gets the value associated with the specified key.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(*TKey*, *TValue*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GeonBit_UI_Utils_SerializableDictionary_2_WriteXml">WriteXml</a></td><td>
Write to xml.</td></tr></table>&nbsp;
<a href="#serializabledictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GeonBit_UI_Utils">GeonBit.UI.Utils Namespace</a><br />