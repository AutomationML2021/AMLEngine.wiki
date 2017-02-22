# MappingExtension.InternalElementDirectlyMappsToSystemUnitClass Method 
 

Test, if an InternalElements RoleRequirement ist directly supported from any SupportedRole of the SystemUnitClass

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool InternalElementDirectlyMappsToSystemUnitClass(
	this InternalElementType internalElement,
	SystemUnitClassType systemUnitClass
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function InternalElementDirectlyMappsToSystemUnitClass ( 
	internalElement As InternalElementType,
	systemUnitClass As SystemUnitClassType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool InternalElementDirectlyMappsToSystemUnitClass(
	InternalElementType^ internalElement, 
	SystemUnitClassType^ systemUnitClass
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean InternalElementDirectlyMappsToSystemUnitClass(
	InternalElementType internalElement,
	SystemUnitClassType systemUnitClass
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElement which should be mapped on a SystemUnitClass</dd><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The SystemUnitClass, which is tested as a Mapping Candidate</dd></dl>

#### Return Value
Type: Boolean<br />The System.Boolean.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>systemUnitClass</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />