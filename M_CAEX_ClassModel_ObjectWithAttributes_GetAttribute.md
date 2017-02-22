# ObjectWithAttributes.GetAttribute Method 
 

Gets the attribute with the specified name.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AttributeType GetAttribute(
	this IObjectWithAttributes objWithAttr,
	string name
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetAttribute ( 
	objWithAttr As IObjectWithAttributes,
	name As String
) As AttributeType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AttributeType^ GetAttribute(
	IObjectWithAttributes^ objWithAttr, 
	String^ name
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AttributeType GetAttribute(
	IObjectWithAttributes objWithAttr,
	String name
)
```


#### Parameters
&nbsp;<dl><dt>objWithAttr</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />The object which should have this attribute</dd><dt>name</dt><dd>Type: System.String<br />The name.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />AttributeType or null if not found.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />