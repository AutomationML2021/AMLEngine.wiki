# XmlNodeExtensions.CreateCAEXWrapper Method 
 

creates CAEX object out of an XML node

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_XmlExtension">CAEX_ClassModel.XmlExtension</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static TypeBase CreateCAEXWrapper(
	this XmlNode node
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateCAEXWrapper ( 
	node As XmlNode
) As TypeBase
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static TypeBase^ CreateCAEXWrapper(
	XmlNode^ node
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static TypeBase CreateCAEXWrapper(
	XmlNode node
)
```


#### Parameters
&nbsp;<dl><dt>node</dt><dd>Type: System.Xml.XmlNode<br />XML node</dd></dl>

#### Return Value
Type: TypeBase<br />CAEXBasicObject

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type XmlNode. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_XmlExtension_XmlNodeExtensions">XmlNodeExtensions Class</a><br /><a href="N_CAEX_ClassModel_XmlExtension">CAEX_ClassModel.XmlExtension Namespace</a><br />