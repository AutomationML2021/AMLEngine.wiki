# BasicExtensions.All Method 
 

Returns a flat list of all attributes of an object, nested attributes inclusive.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static List<AttributeType> All(
	this IObjectWithAttributes obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function All ( 
	obj As IObjectWithAttributes
) As List(Of AttributeType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static List<AttributeType^>^ All(
	IObjectWithAttributes^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static List<AttributeType> All(
	IObjectWithAttributes obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />an object with attributes</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />List<AttributeType>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />