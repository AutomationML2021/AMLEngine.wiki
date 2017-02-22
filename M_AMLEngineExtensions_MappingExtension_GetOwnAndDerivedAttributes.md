# MappingExtension.GetOwnAndDerivedAttributes Method 
 

Get all Attributes of the CAEXObjects, including all own and derived attributes

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<AttributeType> GetOwnAndDerivedAttributes(
	this IObjectWithAttributes objectWithAttributes
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetOwnAndDerivedAttributes ( 
	objectWithAttributes As IObjectWithAttributes
) As IEnumerable(Of AttributeType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<AttributeType^>^ GetOwnAndDerivedAttributes(
	IObjectWithAttributes^ objectWithAttributes
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<AttributeType> GetOwnAndDerivedAttributes(
	IObjectWithAttributes objectWithAttributes
)
```


#### Parameters
&nbsp;<dl><dt>objectWithAttributes</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithAttributes">CAEX_ClassModel.IObjectWithAttributes</a><br />a CaexObject which implements the IObjectWithAttributes Interface</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />Enumerator for the all Attributes of the SystemUnitClass (own and derived)

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />