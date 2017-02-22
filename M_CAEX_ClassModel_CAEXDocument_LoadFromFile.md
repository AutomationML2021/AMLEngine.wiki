# CAEXDocument.LoadFromFile Method 
 

Loading an CAEX file from the specified location.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXDocument LoadFromFile(
	string filename
)
```

**VB**<br />
``` VB
Public Shared Function LoadFromFile ( 
	filename As String
) As CAEXDocument
```

**C++**<br />
``` C++
public:
static CAEXDocument^ LoadFromFile(
	String^ filename
)
```

**J#**<br />
``` J#
public static CAEXDocument LoadFromFile(
	String filename
)
```


#### Parameters
&nbsp;<dl><dt>filename</dt><dd>Type: System.String<br />The CAEX file to load</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a><br />A CAEXDocument containing the file information

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>No root element found! File not valid</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />