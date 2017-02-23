# CAEXBasicObject.CreateCAEXWrapper(*T*) Method (XmlNode)
 

Creates the caex wrapper.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public static T CreateCAEXWrapper<T>(
	XmlNode node
)
where T : CAEXBasicObject

```

**C++**<br />
``` C++
public:
generic<typename T>
where T : CAEXBasicObject
static T CreateCAEXWrapper(
	XmlNode^ node
)
```


#### Parameters
&nbsp;<dl><dt>node</dt><dd>Type: System.Xml.XmlNode<br />The node.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: *T*<br />T.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Don't know how to wrap XML node of type + node.Name;node or</td></tr><tr><td>ArgumentNullException</td><td>node</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_CreateCAEXWrapper">CreateCAEXWrapper Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />