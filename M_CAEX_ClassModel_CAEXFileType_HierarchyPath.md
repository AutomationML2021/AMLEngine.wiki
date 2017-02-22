# CAEXFileType.HierarchyPath Method 
 

Returns the hierarchical full node path of this object, e. g. "plant/unit/tank" or "plant/unit/tank/interface" or "plant/unit/tank/attribute". If the CAEXPath is required, use the method Path which delivers e.g. GUID:interface.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public string HierarchyPath(
	CAEXBasicObject cObj
)
```

**VB**<br />
``` VB
Public Function HierarchyPath ( 
	cObj As CAEXBasicObject
) As String
```

**C++**<br />
``` C++
public:
String^ HierarchyPath(
	CAEXBasicObject^ cObj
)
```

**J#**<br />
``` J#
public String HierarchyPath(
	CAEXBasicObject cObj
)
```


#### Parameters
&nbsp;<dl><dt>cObj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />this</dd></dl>

#### Return Value
Type: String<br />Returns the XML full Node Path. If the CAEXPath is required, use the method Path which delivers e.g. GUID:interface

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />