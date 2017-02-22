# BasicExtensions.GetAttributeValue Method 
 

Returns an attribute value of a given attribute name.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetAttributeValue(
	this IObjectWithAttributes objWithAttr,
	string attName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetAttributeValue ( 
	objWithAttr As IObjectWithAttributes,
	attName As String
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetAttributeValue(
	IObjectWithAttributes^ objWithAttr, 
	String^ attName
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetAttributeValue(
	IObjectWithAttributes objWithAttr,
	String attName
)
```


#### Parameters
&nbsp;<dl><dt>objWithAttr</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />Object with attributes</dd><dt>attName</dt><dd>Type: System.String<br />name of attribute</dd></dl>

#### Return Value
Type: String<br />attribute value, "" if attribute does not exist

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />