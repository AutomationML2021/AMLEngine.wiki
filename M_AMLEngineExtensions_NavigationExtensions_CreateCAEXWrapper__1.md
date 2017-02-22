# NavigationExtensions.CreateCAEXWrapper(*T*) Method (XmlNode)
 

Creates a CAEX_ClassModel object from an XmlNode when the correct target data type is provided.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static T CreateCAEXWrapper<T>(
	this XmlNode node
)
where T : CAEXBasicObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateCAEXWrapper(Of T As CAEXBasicObject) ( 
	node As XmlNode
) As T
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : CAEXBasicObject
static T CreateCAEXWrapper(
	XmlNode^ node
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>node</dt><dd>Type: System.Xml.XmlNode<br />The node.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The CAEX_ClassModel class of the expected result</dd></dl>

#### Return Value
Type: *T*<br />The parent AML object (regarding to the AML-XML hierarchy)

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type XmlNode. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Don't know how to wrap XML node of type + node.Name;node or Argument type, + typeof(T).FullName + , is not same as type of XML node, + caexTypes[node.Name];node or</td></tr><tr><td>ArgumentNullException</td><td>node</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_NavigationExtensions_CreateCAEXWrapper">CreateCAEXWrapper Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />