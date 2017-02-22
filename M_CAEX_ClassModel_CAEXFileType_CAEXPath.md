# CAEXFileType.CAEXPath Method (CAEXBasicObject)
 

Returns the CAEX path of this object, search able with <a href="M_CAEX_ClassModel_CAEXFileType_FindFastByPath">FindFastByPath(String, Boolean)</a> methods. Examples: "plant/unit/tank" or GUID:interface. If the full hierarchical Path is required, use the method HierarchyPath instead which delivers the full node path.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public string CAEXPath(
	CAEXBasicObject cObj
)
```

**VB**<br />
``` VB
Public Function CAEXPath ( 
	cObj As CAEXBasicObject
) As String
```

**C++**<br />
``` C++
public:
String^ CAEXPath(
	CAEXBasicObject^ cObj
)
```

**J#**<br />
``` J#
public String CAEXPath(
	CAEXBasicObject cObj
)
```


#### Parameters
&nbsp;<dl><dt>cObj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />the CAEX object</dd></dl>

#### Return Value
Type: String<br />For classes, it returns the XML full Node Path. For Interface Instances, it returns GUID:InterfaceName.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXFileType_CAEXPath">CAEXPath Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />