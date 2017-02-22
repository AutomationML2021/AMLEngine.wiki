# CAEXBasicObject.CreateCAEXWrapper Method (XmlNode)
 

creates CAEX object out of an XML node, returning CaexBasicObject

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXBasicObject CreateCAEXWrapper(
	XmlNode node
)
```

**VB**<br />
``` VB
Public Shared Function CreateCAEXWrapper ( 
	node As XmlNode
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
static CAEXBasicObject^ CreateCAEXWrapper(
	XmlNode^ node
)
```

**J#**<br />
``` J#
public static CAEXBasicObject CreateCAEXWrapper(
	XmlNode node
)
```


#### Parameters
&nbsp;<dl><dt>node</dt><dd>Type: System.Xml.XmlNode<br />The node.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />CAEXBasicObject

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Don't know how to wrap XML node of type + caexTypes[node.Name];node or</td></tr><tr><td>ArgumentNullException</td><td>node</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_CreateCAEXWrapper">CreateCAEXWrapper Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />