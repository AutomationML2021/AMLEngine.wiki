# BasicExtensions.GetAttribute Method (IObjectWithAttributes, String)
 

Finds an attribute with a given name.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AttributeType GetAttribute(
	this IObjectWithAttributes objWithAttr,
	string attName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetAttribute ( 
	objWithAttr As IObjectWithAttributes,
	attName As String
) As AttributeType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AttributeType^ GetAttribute(
	IObjectWithAttributes^ objWithAttr, 
	String^ attName
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AttributeType GetAttribute(
	IObjectWithAttributes objWithAttr,
	String attName
)
```


#### Parameters
&nbsp;<dl><dt>objWithAttr</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />object with list of atributes</dd><dt>attName</dt><dd>Type: System.String<br />attribute name</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />attribute, null if not successful

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_GetAttribute">GetAttribute Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />