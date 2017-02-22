# ActionExtensions.ForEachSupportedRoleClass Method 
 

perform an action on each supported RoleClass in the systemUnitClass

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void ForEachSupportedRoleClass(
	this SystemUnitClassType systemUnitClass,
	Action<SupportedRoleClassType> action
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ForEachSupportedRoleClass ( 
	systemUnitClass As SystemUnitClassType,
	action As Action(Of SupportedRoleClassType)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void ForEachSupportedRoleClass(
	SystemUnitClassType^ systemUnitClass, 
	Action<SupportedRoleClassType^>^ action
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void ForEachSupportedRoleClass(
	SystemUnitClassType systemUnitClass,
	Action<SupportedRoleClassType> action
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />the systemUnitClass</dd><dt>action</dt><dd>Type: System.Action(<a href="T_CAEX_ClassModel_SupportedRoleClassType">SupportedRoleClassType</a>)<br />the action</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />