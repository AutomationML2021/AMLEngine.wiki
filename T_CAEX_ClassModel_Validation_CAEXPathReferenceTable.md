# CAEXPathReferenceTable Class
 

Class CAEXPathReferenceTable is used for a CAEXTable containing Elements with Path-References to other Elements


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection</a>(<a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>))<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEX_ClassModel.Validation.CAEXTable</a>(<a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.Validation.CAEXPathReferenceTable<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class CAEXPathReferenceTable : CAEXTable<ReferenceElement>
```

**VB**<br />
``` VB
Public Class CAEXPathReferenceTable
	Inherits CAEXTable(Of ReferenceElement)
```

**C++**<br />
``` C++
public ref class CAEXPathReferenceTable : public CAEXTable<ReferenceElement^>
```

**J#**<br />
``` J#
public class CAEXPathReferenceTable extends CAEXTable<ReferenceElement>
```

The CAEXPathReferenceTable type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXPathReferenceTable__ctor">CAEXPathReferenceTable</a></td><td>
Initializes a new instance of the CAEXPathReferenceTable class</td></tr></table>&nbsp;
<a href="#caexpathreferencetable-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_CAEXTable_1_IsIdTable">IsIdTable</a></td><td>
Gets or sets a value indicating whether this instance is an identifier table (the key is the ID-Attribute of a caex element)
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_CAEXTable_1_IsPathTable">IsPathTable</a></td><td>
Gets or sets a value indicating whether this instance is a path table.
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_CAEXTable_1_Item">Item</a></td><td>
Gets or sets the <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection(T)</a> with the specified key.
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr></table>&nbsp;
<a href="#caexpathreferencetable-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_Add">Add</a></td><td>
Overrides base method to add elements with the specified key.
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_CaexElement">CaexElement</a></td><td>
Gets the first CAEX-Element, associated with the specified key
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_CaexElements">CaexElements</a></td><td>
Gets all CAEX-Elements, associated with the specified key
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_ContainsKey">ContainsKey</a></td><td>
Determines whether the dictionary contains the specified key.
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXPathReferenceTable_Key">Key</a></td><td>
Gives the normalized Key for a CAEXPath, as it is used to access elements in the table.
 (Overrides <a href="M_CAEX_ClassModel_Validation_CAEXTable_1_Key">CAEXTable(T).Key(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_Remove">Remove</a></td><td>
Overrides base method to remove elements with the specified key.
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_TryGetValue">TryGetValue</a></td><td>
Overrides base method to get the elements related to the key.
 (Inherited from <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T)</a>.)</td></tr></table>&nbsp;
<a href="#caexpathreferencetable-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />