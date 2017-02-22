# CAEXFileType.GetFileNamePath Method 
 

Retrieves the file name including full path out of the CAEX document.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetFileNamePath(
	XmlElement CaexFileNode
)
```

**VB**<br />
``` VB
Public Shared Function GetFileNamePath ( 
	CaexFileNode As XmlElement
) As String
```

**C++**<br />
``` C++
public:
static String^ GetFileNamePath(
	XmlElement^ CaexFileNode
)
```

**J#**<br />
``` J#
public static String GetFileNamePath(
	XmlElement CaexFileNode
)
```


#### Parameters
&nbsp;<dl><dt>CaexFileNode</dt><dd>Type: System.Xml.XmlElement<br />The caex file node.</dd></dl>

#### Return Value
Type: String<br />the file name including full path of the CAEX document

## Remarks
copied from externalization extensions

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />