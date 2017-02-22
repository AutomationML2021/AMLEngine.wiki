# XmlNodeExtensions.Elements Method 
 

Get all child Elements of the specified element with the specified node name.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_XmlExtension">CAEX_ClassModel.XmlExtension</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<XmlNode> Elements(
	this XmlNode element,
	string Name
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Elements ( 
	element As XmlNode,
	Name As String
) As IEnumerable(Of XmlNode)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<XmlNode^>^ Elements(
	XmlNode^ element, 
	String^ Name
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<XmlNode> Elements(
	XmlNode element,
	String Name
)
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: System.Xml.XmlNode<br />The element.</dd><dt>Name</dt><dd>Type: System.String<br />The name of the node.</dd></dl>

#### Return Value
Type: IEnumerable(XmlNode)<br />IEnumerable<XmlElement>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type XmlNode. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_XmlExtension_XmlNodeExtensions">XmlNodeExtensions Class</a><br /><a href="N_CAEX_ClassModel_XmlExtension">CAEX_ClassModel.XmlExtension Namespace</a><br />