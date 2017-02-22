# ObjectWithAttributes.SetAttributeValue Method (IObjectWithAttributes, String, String, String, String, String, String)
 

Sets an attribute value (creates attribute if it does not exist).

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AttributeType SetAttributeValue(
	this IObjectWithAttributes objWithAttr,
	string attName,
	string attValue,
	string defaultValue,
	string description,
	string attUnit,
	string attAttributeDataType
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SetAttributeValue ( 
	objWithAttr As IObjectWithAttributes,
	attName As String,
	attValue As String,
	defaultValue As String,
	description As String,
	attUnit As String,
	attAttributeDataType As String
) As AttributeType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AttributeType^ SetAttributeValue(
	IObjectWithAttributes^ objWithAttr, 
	String^ attName, 
	String^ attValue, 
	String^ defaultValue, 
	String^ description, 
	String^ attUnit, 
	String^ attAttributeDataType
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AttributeType SetAttributeValue(
	IObjectWithAttributes objWithAttr,
	String attName,
	String attValue,
	String defaultValue,
	String description,
	String attUnit,
	String attAttributeDataType
)
```


#### Parameters
&nbsp;<dl><dt>objWithAttr</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />parent object</dd><dt>attName</dt><dd>Type: System.String<br />attribute name</dd><dt>attValue</dt><dd>Type: System.String<br />attribute value</dd><dt>defaultValue</dt><dd>Type: System.String<br />attribute defaultValue</dd><dt>description</dt><dd>Type: System.String<br />attribute description</dd><dt>attUnit</dt><dd>Type: System.String<br />attribute unit</dd><dt>attAttributeDataType</dt><dd>Type: System.String<br />attribute data type</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />attribute

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes Class</a><br /><a href="Overload_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue">SetAttributeValue Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />