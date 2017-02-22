# CAEXDocument.LoadFromBinary Method 
 

Loading a CAEX file from the specified Byte-Array.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXDocument LoadFromBinary(
	byte[] binary
)
```

**VB**<br />
``` VB
Public Shared Function LoadFromBinary ( 
	binary As Byte()
) As CAEXDocument
```

**C++**<br />
``` C++
public:
static CAEXDocument^ LoadFromBinary(
	array<unsigned char>^ binary
)
```

**J#**<br />
``` J#
public static CAEXDocument LoadFromBinary(
	byte[] binary
)
```


#### Parameters
&nbsp;<dl><dt>binary</dt><dd>Type: System.Byte[]<br />The CAEX file to load</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a><br />A CAEXDocument containing the CAEX-Nodes

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>No root element found! File not valid</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />