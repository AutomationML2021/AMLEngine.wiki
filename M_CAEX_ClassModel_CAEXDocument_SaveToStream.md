# CAEXDocument.SaveToStream Method 
 

gets a binary Stream, containing the current document's xml with UT8 Encoding.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public Stream SaveToStream(
	bool prettyPrint
)
```

**VB**<br />
``` VB
Public Function SaveToStream ( 
	prettyPrint As Boolean
) As Stream
```

**C++**<br />
``` C++
public:
Stream^ SaveToStream(
	bool prettyPrint
)
```

**J#**<br />
``` J#
public Stream SaveToStream(
	boolean prettyPrint
)
```


#### Parameters
&nbsp;<dl><dt>prettyPrint</dt><dd>Type: System.Boolean<br />Set to true, if pretty printing is desired</dd></dl>

#### Return Value
Type: Stream<br />The binary formatted Stream, containing the XML of the Document.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />