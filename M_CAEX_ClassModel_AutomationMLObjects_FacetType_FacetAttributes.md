# FacetType.FacetAttributes Method 
 

gets all facet attributes which can be related to the specified source attribute. if a relation is not defined, no elements are returned.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<AttributeType> FacetAttributes(
	this AttributeType sourceAttribute
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FacetAttributes ( 
	sourceAttribute As AttributeType
) As IEnumerable(Of AttributeType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<AttributeType^>^ FacetAttributes(
	AttributeType^ sourceAttribute
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<AttributeType> FacetAttributes(
	AttributeType sourceAttribute
)
```


#### Parameters
&nbsp;<dl><dt>sourceAttribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />\[Missing <param name="sourceAttribute"/> documentation for "M:CAEX_ClassModel.AutomationMLObjects.FacetType.FacetAttributes(CAEX_ClassModel.AttributeType)"\]</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType Class</a><br /><a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects Namespace</a><br />