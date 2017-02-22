# FacetType.NotAssignedParentAttributes Method 
 

Get the parent attributes which are yet not assigned with the facet

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<AttributeType> NotAssignedParentAttributes(
	this InternalElementType facet
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function NotAssignedParentAttributes ( 
	facet As InternalElementType
) As IEnumerable(Of AttributeType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<AttributeType^>^ NotAssignedParentAttributes(
	InternalElementType^ facet
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<AttributeType> NotAssignedParentAttributes(
	InternalElementType facet
)
```


#### Parameters
&nbsp;<dl><dt>facet</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The facet.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />IEnumerable<AttributeType>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
From structured attributes, which contain sub attributes, only the root attributes are considered.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType Class</a><br /><a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects Namespace</a><br />