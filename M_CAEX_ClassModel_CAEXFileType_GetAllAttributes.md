# CAEXFileType.GetAllAttributes Method 
 

Retrieves all attributes and child attributes as a flat list.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public List<AttributeType> GetAllAttributes(
	IObjectWithAttributes objWithAttributes
)
```

**VB**<br />
``` VB
Public Function GetAllAttributes ( 
	objWithAttributes As IObjectWithAttributes
) As List(Of AttributeType)
```

**C++**<br />
``` C++
public:
List<AttributeType^>^ GetAllAttributes(
	IObjectWithAttributes^ objWithAttributes
)
```

**J#**<br />
``` J#
public List<AttributeType> GetAllAttributes(
	IObjectWithAttributes objWithAttributes
)
```


#### Parameters
&nbsp;<dl><dt>objWithAttributes</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />The parent object containing Attributes, e.g. an InternalElement.</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />A list of Attributes.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />