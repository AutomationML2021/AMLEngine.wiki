# MappingExtension.InternalElementMappsToSystemUnitClassWithAncestorRole Method 
 

Test, if an InternalElements RoleRequirement is supported from any SupportedRole of the SystemUnitClass and the SupportedRole is an Ancestor of the Required Role. The returned result is the Ancestor Generation of the Supported Role (-1=no Ancestor, 0=Identical, 1=Parent, 2=GrandParent, ...)

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static int InternalElementMappsToSystemUnitClassWithAncestorRole(
	this InternalElementType internalElement,
	SystemUnitClassType systemUnitClass,
	out SupportedRoleClassType supportedRole
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function InternalElementMappsToSystemUnitClassWithAncestorRole ( 
	internalElement As InternalElementType,
	systemUnitClass As SystemUnitClassType,
	<OutAttribute> ByRef supportedRole As SupportedRoleClassType
) As Integer
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static int InternalElementMappsToSystemUnitClassWithAncestorRole(
	InternalElementType^ internalElement, 
	SystemUnitClassType^ systemUnitClass, 
	[OutAttribute] SupportedRoleClassType^% supportedRole
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static int InternalElementMappsToSystemUnitClassWithAncestorRole(
	InternalElementType internalElement,
	SystemUnitClassType systemUnitClass,
	/** @attribute OutAttribute */ /** @ref */SupportedRoleClassType supportedRole
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElement which should be mapped on a SystemUnitClass</dd><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The SystemUnitClass, which is tested as a Mapping Candidate</dd><dt>supportedRole</dt><dd>Type: <a href="T_CAEX_ClassModel_SupportedRoleClassType">CAEX_ClassModel.SupportedRoleClassType</a><br />The SupportedRole of the SystemUnitClass, which is the nearest generation to the required role</dd></dl>

#### Return Value
Type: Int32<br />Ancestor Generation

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>systemUnitClass</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />