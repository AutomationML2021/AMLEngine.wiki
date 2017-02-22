# XmlNodeExtensions.getFullNodePath Method 
 

Getting the full path from document root to the specified XmlNode. As name of an XmlNode is the value of the contained attribute "name" taken. Hierarchies are separated via the path separator (slash '/'). The name of the document root element CAEXFile is not contained in the path.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_XmlExtension">CAEX_ClassModel.XmlExtension</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string getFullNodePath(
	this XmlNode xmlNode
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function getFullNodePath ( 
	xmlNode As XmlNode
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ getFullNodePath(
	XmlNode^ xmlNode
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String getFullNodePath(
	XmlNode xmlNode
)
```


#### Parameters
&nbsp;<dl><dt>xmlNode</dt><dd>Type: System.Xml.XmlNode<br />The XmlNode to get the full path for</dd></dl>

#### Return Value
Type: String<br />The full path from the document root element to the given XmlNode. The path contains of values of the "name" attribute of the XmlNodes. If no such attribute exists in the current node, the xml tag name is used instead.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type XmlNode. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_XmlExtension_XmlNodeExtensions">XmlNodeExtensions Class</a><br /><a href="N_CAEX_ClassModel_XmlExtension">CAEX_ClassModel.XmlExtension Namespace</a><br />