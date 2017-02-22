# ListAttribute.CreateListAttribute Method 
 

Creates a new list attribute for an element which can have attributes.

**Namespace:**&nbsp;<a href="N_AML_ListAttribute">AML.ListAttribute</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AttributeType CreateListAttribute(
	this IObjectWithAttributes element,
	string attributeName,
	int itemsCount,
	string itemType,
	string itemName = "item",
	bool isOrderedList = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateListAttribute ( 
	element As IObjectWithAttributes,
	attributeName As String,
	itemsCount As Integer,
	itemType As String,
	Optional itemName As String = "item",
	Optional isOrderedList As Boolean = false
) As AttributeType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AttributeType^ CreateListAttribute(
	IObjectWithAttributes^ element, 
	String^ attributeName, 
	int itemsCount, 
	String^ itemType, 
	String^ itemName = L"item", 
	bool isOrderedList = false
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AttributeType CreateListAttribute(
	IObjectWithAttributes element,
	String attributeName,
	int itemsCount,
	String itemType,
	String itemName = "item",
	boolean isOrderedList = false
)
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />The element.</dd><dt>attributeName</dt><dd>Type: System.String<br />Name of the new list attribute.</dd><dt>itemsCount</dt><dd>Type: System.Int32<br />The items count for initialization of the containing attribute items.</dd><dt>itemType</dt><dd>Type: System.String<br />Type of the item (unique for all items).</dd><dt>itemName (Optional)</dt><dd>Type: System.String<br />Name of the item (ignored if an ordered list is created). When an item attribute is created, the item Name gets the item index added to this name.</dd><dt>isOrderedList (Optional)</dt><dd>Type: System.Boolean<br />if set to `true` the list is an ordered list.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />The list AttributeType.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ListAttribute_ListAttribute">ListAttribute Class</a><br /><a href="N_AML_ListAttribute">AML.ListAttribute Namespace</a><br />