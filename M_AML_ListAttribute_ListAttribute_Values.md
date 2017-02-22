# ListAttribute.Values Method 
 

Gets the values of all items in the list attribute

**Namespace:**&nbsp;<a href="N_AML_ListAttribute">AML.ListAttribute</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> Values(
	this AttributeType attribute
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Values ( 
	attribute As AttributeType
) As IEnumerable(Of String)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<String^>^ Values(
	AttributeType^ attribute
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<String> Values(
	AttributeType attribute
)
```


#### Parameters
&nbsp;<dl><dt>attribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />The attribute.</dd></dl>

#### Return Value
Type: IEnumerable(String)

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ListAttribute_ListAttribute">ListAttribute Class</a><br /><a href="N_AML_ListAttribute">AML.ListAttribute Namespace</a><br />