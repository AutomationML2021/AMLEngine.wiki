# CAEXDocument.TablesForDocument Method 
 

Gets the Tables for the CAEXDocument, which is a Wrapper around the specified XmlDocument.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXTables TablesForDocument(
	XmlDocument doc
)
```

**VB**<br />
``` VB
Public Shared Function TablesForDocument ( 
	doc As XmlDocument
) As CAEXTables
```

**C++**<br />
``` C++
public:
static CAEXTables^ TablesForDocument(
	XmlDocument^ doc
)
```

**J#**<br />
``` J#
public static CAEXTables TablesForDocument(
	XmlDocument doc
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: System.Xml.XmlDocument<br />The XmlDocument</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables</a><br />Managed CAEXTables for the CAEXDocument, wrapping this XmlDocument.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />