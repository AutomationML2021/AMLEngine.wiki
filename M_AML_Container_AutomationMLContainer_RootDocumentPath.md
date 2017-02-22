# AutomationMLContainer.RootDocumentPath Method 
 

Gets the file path to the root aml document when the container is already extracted. <a href="M_AML_Container_AutomationMLContainer_Extract">Extract(DirectoryInfo)</a> If the container is created from a stream source or no root document is found, the return value is `string.Empty`.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public string RootDocumentPath(
	DirectoryInfo dirInfo
)
```

**VB**<br />
``` VB
Public Function RootDocumentPath ( 
	dirInfo As DirectoryInfo
) As String
```

**C++**<br />
``` C++
public:
String^ RootDocumentPath(
	DirectoryInfo^ dirInfo
)
```

**J#**<br />
``` J#
public String RootDocumentPath(
	DirectoryInfo dirInfo
)
```


#### Parameters
&nbsp;<dl><dt>dirInfo</dt><dd>Type: System.IO.DirectoryInfo<br />The directory which was used for extraction.</dd></dl>

#### Return Value
Type: String<br />System.String.

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />