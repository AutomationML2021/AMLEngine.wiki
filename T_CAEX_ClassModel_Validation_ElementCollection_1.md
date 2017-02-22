# ElementCollection(*T*) Class
 

Class ElementCollection is a List of XmlElements or <a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>. This class overrides the Contains-Method.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;CAEX_ClassModel.Validation.ElementCollection(T)<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class ElementCollection<T> : IList<T>, 
	ICollection<T>, IEnumerable<T>, IEnumerable

```

**VB**<br />
``` VB
Public Class ElementCollection(Of T)
	Implements IList(Of T), ICollection(Of T), 
	IEnumerable(Of T), IEnumerable
```

**C++**<br />
``` C++
generic<typename T>
public ref class ElementCollection : IList<T>, 
	ICollection<T>, IEnumerable<T>, IEnumerable
```

**J#**<br />
``` J#

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Should be either XmlElement or <a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>.</dd></dl>&nbsp;
The ElementCollection(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1__ctor">ElementCollection(T)</a></td><td>
Initializes a new instance of the ElementCollection(T) class</td></tr></table>&nbsp;
<a href="#elementcollection(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ElementCollection_1_Count">Count</a></td><td>
Gets the number of elements contained in the ICollection(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ElementCollection_1_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection(T) is read-only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ElementCollection_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.</td></tr></table>&nbsp;
<a href="#elementcollection(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_Add">Add</a></td><td>
Adds an item to the ICollection(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_Clear">Clear</a></td><td>
Removes all items from the ICollection(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_Contains">Contains</a></td><td>
Determines whether the ICollection(T) contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_CopyTo">CopyTo</a></td><td>
Copies the array elements, starting from the specified index, to the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_Elements">Elements</a></td><td>
If the collection contains ReferenceElements, alls ReferenceElements with a reference to the XmlElement are returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_IndexOf">IndexOf</a></td><td>
Determines the index of a specific item in the IList(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_Insert">Insert</a></td><td>
Inserts an item to the IList(T) at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_Remove">Remove</a></td><td>
Removes the first occurrence of a specific object from the ICollection(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_RemoveAt">RemoveAt</a></td><td>
Removes the IList(T) item at the specified index.</td></tr></table>&nbsp;
<a href="#elementcollection(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_FindCaexObjectByName">FindCaexObjectByName</a></td><td>
Find a Caex-Object by Name in the provided Collection of CAEXObjects
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr></table>&nbsp;
<a href="#elementcollection(*t*)-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_CAEX_ClassModel_Validation_ElementCollection_1_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td>
Gibt einen Enumerator zurück, der eine Auflistung durchläuft.</td></tr></table>&nbsp;
<a href="#elementcollection(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />