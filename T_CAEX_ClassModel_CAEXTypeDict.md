# CAEXTypeDict Class
 

Class CAEXTypeDict is a Dictionary of all CAEX - WrapperClass Types, defined in the CAEX_ClassModel. The TypeName is used as a key. This Class is a singleton.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Collections.Generic.Dictionary(String, Type)<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.CAEXTypeDict<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class CAEXTypeDict : Dictionary<string, Type>
```

**VB**<br />
``` VB
Public Class CAEXTypeDict
	Inherits Dictionary(Of String, Type)
```

**C++**<br />
``` C++
public ref class CAEXTypeDict : public Dictionary<String^, Type^>
```

**J#**<br />
``` J#
public class CAEXTypeDict extends Dictionary<String, Type>
```

The CAEXTypeDict type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXTypeDict_Item">Item</a></td><td>
Gets or sets the value associated with the specified key.</td></tr></table>&nbsp;
<a href="#caextypedict-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXTypeDict_ContainsKey">ContainsKey</a></td><td>
Determines whether the Dictionary contains the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXTypeDict_Key">Key</a></td><td>
The Key for Dictionary access</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXTypeDict_TryGetValue">TryGetValue</a></td><td>
Tries to get the value.</td></tr></table>&nbsp;
<a href="#caextypedict-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXTypeDict_Creators">Creators</a></td><td>
A dictinory, containing creation methods for caex elements, the typename is used as a dictionary key</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_CAEXTypeDict_Instance">Instance</a></td><td>
The singleton instance of the CAEXType Dictionary</td></tr></table>&nbsp;
<a href="#caextypedict-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />