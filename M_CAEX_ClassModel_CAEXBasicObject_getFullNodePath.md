# CAEXBasicObject.getFullNodePath Method 
 

Getting the full path from document root to the specified XmlNode. As name of an XmlNode is the value of the contained attribute "name" taken. Hierarchies are separated via the path separator (slash '/'). The name of the document root element CAEXFile is not contained in the path.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public string getFullNodePath(
	XmlNode xmlNode
)
```

**VB**<br />
``` VB
Public Function getFullNodePath ( 
	xmlNode As XmlNode
) As String
```

**C++**<br />
``` C++
public:
String^ getFullNodePath(
	XmlNode^ xmlNode
)
```

**J#**<br />
``` J#
public String getFullNodePath(
	XmlNode xmlNode
)
```


#### Parameters
&nbsp;<dl><dt>xmlNode</dt><dd>Type: System.Xml.XmlNode<br />The XmlNode to get the full path for</dd></dl>

#### Return Value
Type: String<br />The full path from the document root element to the given XmlNode. The path contains of values of the "name" attribute of the XmlNodes. If no such attribute exists in the current node, the xml tag name is used instead.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />