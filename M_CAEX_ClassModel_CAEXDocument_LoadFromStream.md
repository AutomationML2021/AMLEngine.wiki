# CAEXDocument.LoadFromStream Method 
 

A CAEX_ClassModel is loaded from an Input-Stream with UTF8-Encoding

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXDocument LoadFromStream(
	Stream inStream
)
```

**VB**<br />
``` VB
Public Shared Function LoadFromStream ( 
	inStream As Stream
) As CAEXDocument
```

**C++**<br />
``` C++
public:
static CAEXDocument^ LoadFromStream(
	Stream^ inStream
)
```

**J#**<br />
``` J#
public static CAEXDocument LoadFromStream(
	Stream inStream
)
```


#### Parameters
&nbsp;<dl><dt>inStream</dt><dd>Type: System.IO.Stream<br />XML-Formatted Input-Stream</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a><br />A CAEXDocument containing the CAEX-Nodes

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>No root element 'CAEXFile' found! File not valid</td></tr><tr><td>ArgumentException</td><td>No Input Data to read!</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />