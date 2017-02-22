# FacetType.FindAttributeWithPath Method 
 

Tries to find an attribute among the attributes of the specified objectWithAttributes which is uniquely identified with the specified attribute path. The attribute path should be a concatenation of names of nested attributes - don't use the full node path to locate an attribute with this method <a href="P_CAEX_ClassModel_AttributeType_AttributePath">AttributePath</a>.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AttributeType FindAttributeWithPath(
	this IObjectWithAttributes objectWithAttributes,
	string attributePath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindAttributeWithPath ( 
	objectWithAttributes As IObjectWithAttributes,
	attributePath As String
) As AttributeType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AttributeType^ FindAttributeWithPath(
	IObjectWithAttributes^ objectWithAttributes, 
	String^ attributePath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AttributeType FindAttributeWithPath(
	IObjectWithAttributes objectWithAttributes,
	String attributePath
)
```


#### Parameters
&nbsp;<dl><dt>objectWithAttributes</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />The object, containing the attribute which is searched</dd><dt>attributePath</dt><dd>Type: System.String<br />The attribute path.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />the identified attribute as an AttributeType or `null`, if no attribute is identified.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType Class</a><br /><a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects Namespace</a><br />