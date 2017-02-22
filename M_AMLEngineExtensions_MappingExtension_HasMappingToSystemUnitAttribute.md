# MappingExtension.HasMappingToSystemUnitAttribute Method 
 

An InternalElement is searched for a MappingObject, which has an AttributeNameMapping with a SystemUnitAttributeName, which is equal to the name of the input attribute

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool HasMappingToSystemUnitAttribute(
	this InternalElementType internalElement,
	AttributeType attribute
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasMappingToSystemUnitAttribute ( 
	internalElement As InternalElementType,
	attribute As AttributeType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool HasMappingToSystemUnitAttribute(
	InternalElementType^ internalElement, 
	AttributeType^ attribute
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean HasMappingToSystemUnitAttribute(
	InternalElementType internalElement,
	AttributeType attribute
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />the InternalElement which is searched for a mappingObject</dd><dt>attribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />the input Attribute for which a matching AttributeNameMapping is searched</dd></dl>

#### Return Value
Type: Boolean<br />true, if a matching AttributeNameMapping is found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>attribute</td></tr><tr><td>ArgumentException</td><td>attribute input parameter has no value for name</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />