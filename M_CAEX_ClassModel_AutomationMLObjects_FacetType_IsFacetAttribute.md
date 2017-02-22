# FacetType.IsFacetAttribute Method 
 

Determines, if the attribute is an attribute of a facet.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsFacetAttribute(
	this AttributeType facetAttribute
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsFacetAttribute ( 
	facetAttribute As AttributeType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsFacetAttribute(
	AttributeType^ facetAttribute
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsFacetAttribute(
	AttributeType facetAttribute
)
```


#### Parameters
&nbsp;<dl><dt>facetAttribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />The facet attribute.</dd></dl>

#### Return Value
Type: Boolean<br />InternalElementType.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType Class</a><br /><a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects Namespace</a><br />