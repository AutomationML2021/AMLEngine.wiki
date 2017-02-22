# ListAttribute.AddListItem Method 
 

Adds an additional list item attribute to the list attribute. If the List attribute already contains some items, the new item will have the same item type as the already existing items. If this is the first item, the sopecified itemType is used as the attribute data type. If no itemType is defined, the default datatype for the list item is "xs:string". The Item name is automatically set to the Index if the List attribute is an orderd list, otherwise the defined itemName is used.

**Namespace:**&nbsp;<a href="N_AML_ListAttribute">AML.ListAttribute</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AttributeType AddListItem(
	this AttributeType attribute,
	string itemType = "",
	string itemName = "item"
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddListItem ( 
	attribute As AttributeType,
	Optional itemType As String = "",
	Optional itemName As String = "item"
) As AttributeType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AttributeType^ AddListItem(
	AttributeType^ attribute, 
	String^ itemType = L"", 
	String^ itemName = L"item"
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AttributeType AddListItem(
	AttributeType attribute,
	String itemType = "",
	String itemName = "item"
)
```


#### Parameters
&nbsp;<dl><dt>attribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />The List attribute.</dd><dt>itemType (Optional)</dt><dd>Type: System.String<br />Type of the new item (ignored for a list attribute containing items)</dd><dt>itemName (Optional)</dt><dd>Type: System.String<br />Name of the item (ignored for an ordered list attribute).</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />the added list item Attribute.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ListAttribute_ListAttribute">ListAttribute Class</a><br /><a href="N_AML_ListAttribute">AML.ListAttribute Namespace</a><br />