# ListAttribute.ConvertToListAttribute Method 
 

Changes the semantic of the specified attribute and converts to a list attribute. A first item is added to the List attribute which is initialized with valued from the converted attribute. If the Attribute is already a list attribute or the attribute contains child attributes it will not be converted.

**Namespace:**&nbsp;<a href="N_AML_ListAttribute">AML.ListAttribute</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool ConvertToListAttribute(
	this AttributeType attribute,
	string itemName = "item"
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ConvertToListAttribute ( 
	attribute As AttributeType,
	Optional itemName As String = "item"
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool ConvertToListAttribute(
	AttributeType^ attribute, 
	String^ itemName = L"item"
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean ConvertToListAttribute(
	AttributeType attribute,
	String itemName = "item"
)
```


#### Parameters
&nbsp;<dl><dt>attribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />The attribute.</dd><dt>itemName (Optional)</dt><dd>Type: System.String<br />The name of the converted item</dd></dl>

#### Return Value
Type: Boolean<br />true, if the conversion was done, otherwise false.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ListAttribute_ListAttribute">ListAttribute Class</a><br /><a href="N_AML_ListAttribute">AML.ListAttribute Namespace</a><br />