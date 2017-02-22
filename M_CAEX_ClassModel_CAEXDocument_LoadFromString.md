# CAEXDocument.LoadFromString Method 
 

Loading an CAEX file from the specified string.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXDocument LoadFromString(
	string XmlString
)
```

**VB**<br />
``` VB
Public Shared Function LoadFromString ( 
	XmlString As String
) As CAEXDocument
```

**C++**<br />
``` C++
public:
static CAEXDocument^ LoadFromString(
	String^ XmlString
)
```

**J#**<br />
``` J#
public static CAEXDocument LoadFromString(
	String XmlString
)
```


#### Parameters
&nbsp;<dl><dt>XmlString</dt><dd>Type: System.String<br />The CAEX file to load</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a><br />A CAEXDocument containing the CAEX-Nodes

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>No root element 'CAEXFile' found! File not valid</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />