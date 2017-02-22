# CAEXTable(*T*) Class
 

Class CAEXTable is a Dictionary of CAEX-Elements. The Type of the Element is either a plane XmlElement or a <a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>. The ReferenceElement is used, if the Dictionary manages Cross-References between CAEX-Elements. The Xml-Element is used to register the XmlNode Information of a CAEX-Element. The CAEXTable Class doesn't store the CAEXWrapper Classes for a CAEX-Element, as the old HashTables in the <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a> did, but only the plane XmlNodes. A CAEXWrapper will only be created, if a Node is accessed to return such a CAEXWrapper. Any Dictionary, Element-Tables and Cross-Reference-Tables may have multiple associated Elements to the same Key. This is due to the fact, that CAEX-Documents may contain errors (multiple InternalElements using the same ID) . The ambiguities are hold in the Table until a Repair Method is called. To add or remove Elements the Update Methods in the <a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables</a> Class should be used. If you directly manipulate the Entries in the Tables, the Validation Methods may create unwanted Side Effects.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection</a>(*T*))<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.Validation.CAEXTable(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_Validation_CAEXPathReferenceTable">CAEX_ClassModel.Validation.CAEXPathReferenceTable</a><br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class CAEXTable<T> : Dictionary<string, ElementCollection<T>>

```

**VB**<br />
``` VB
Public Class CAEXTable(Of T)
	Inherits Dictionary(Of String, ElementCollection(Of T))
```

**C++**<br />
``` C++
generic<typename T>
public ref class CAEXTable : public Dictionary<String^, ElementCollection<T>^>
```

**J#**<br />
``` J#

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Types XmlElement or <a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a> are allowed.</dd></dl>&nbsp;
The CAEXTable(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1__ctor">CAEXTable(T)</a></td><td>
Initializes a new instance of the CAEXTable(T) class</td></tr></table>&nbsp;
<a href="#caextable(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_CAEXTable_1_IsIdTable">IsIdTable</a></td><td>
Gets or sets a value indicating whether this instance is an identifier table (the key is the ID-Attribute of a caex element)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_CAEXTable_1_IsPathTable">IsPathTable</a></td><td>
Gets or sets a value indicating whether this instance is a path table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_CAEXTable_1_Item">Item</a></td><td>
Gets or sets the <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection(T)</a> with the specified key.</td></tr></table>&nbsp;
<a href="#caextable(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_Add">Add</a></td><td>
Overrides base method to add elements with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_CaexElement">CaexElement</a></td><td>
Gets the first CAEX-Element, associated with the specified key</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_CaexElements">CaexElements</a></td><td>
Gets all CAEX-Elements, associated with the specified key</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_ContainsKey">ContainsKey</a></td><td>
Determines whether the dictionary contains the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_Key">Key</a></td><td>
If the table is an ID - table the specified key might be any string representation representing a guid. To be able to access items in the table, the string-representation is first transformed to the guid and than the guid is converted to a normalized string representation which than is used as the key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_Remove">Remove</a></td><td>
Overrides base method to remove elements with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_CAEXTable_1_TryGetValue">TryGetValue</a></td><td>
Overrides base method to get the elements related to the key.</td></tr></table>&nbsp;
<a href="#caextable(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />