# NavigationExtensions.CreateCAEXWrapper Method (XmlNode)
 

creates CAEX object out of an XML node

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXBasicObject CreateCAEXWrapper(
	this XmlNode node
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateCAEXWrapper ( 
	node As XmlNode
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXBasicObject^ CreateCAEXWrapper(
	XmlNode^ node
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXBasicObject CreateCAEXWrapper(
	XmlNode node
)
```


#### Parameters
&nbsp;<dl><dt>node</dt><dd>Type: System.Xml.XmlNode<br />The node.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />CAEXBasicObject

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type XmlNode. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Don't know how to wrap XML node of type + caexTypes[node.Name];node or</td></tr><tr><td>ArgumentNullException</td><td>node</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_NavigationExtensions_CreateCAEXWrapper">CreateCAEXWrapper Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />