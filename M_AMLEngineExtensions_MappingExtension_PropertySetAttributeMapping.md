# MappingExtension.PropertySetAttributeMapping Method 
 

This Extension Methods performs a search on the systemUnitClass and its elements for any InternalElement with an assigned PropertySet and an assigned MappingObject and AttributeNameMapping, which has a SystemUnitAttributeName, which maps to the Name of the input attribute. It returns the InternalElement Object, if it is found, otherwise the result is null

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InternalElementType PropertySetAttributeMapping(
	this SystemUnitClassType systemUnitClass,
	AttributeType attribute
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PropertySetAttributeMapping ( 
	systemUnitClass As SystemUnitClassType,
	attribute As AttributeType
) As InternalElementType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InternalElementType^ PropertySetAttributeMapping(
	SystemUnitClassType^ systemUnitClass, 
	AttributeType^ attribute
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InternalElementType PropertySetAttributeMapping(
	SystemUnitClassType systemUnitClass,
	AttributeType attribute
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The SystemUnitClass to which the input attribute belongs to</dd><dt>attribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />The input attribute for which an attribute Name Mapping is searched</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />The InternalElement which has the matching AttributeNameMapping for the input attribute or null if not found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>attribute</td></tr><tr><td>ArgumentException</td><td>attribute input parameter has no value for name</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />