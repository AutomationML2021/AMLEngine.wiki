# BasicExtensions.HasRoleReference Method (SystemUnitClassType, RoleClassType)
 

Checks, if a role reference to the RoleClass is present in the SupportedRoleClasses of the given systemUnitClass.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool HasRoleReference(
	this SystemUnitClassType Suc,
	RoleClassType RoleClass
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasRoleReference ( 
	Suc As SystemUnitClassType,
	RoleClass As RoleClassType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool HasRoleReference(
	SystemUnitClassType^ Suc, 
	RoleClassType^ RoleClass
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean HasRoleReference(
	SystemUnitClassType Suc,
	RoleClassType RoleClass
)
```


#### Parameters
&nbsp;<dl><dt>Suc</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />system unit class</dd><dt>RoleClass</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleClassType">CAEX_ClassModel.RoleClassType</a><br />role</dd></dl>

#### Return Value
Type: Boolean<br />`true` if [has role reference] [the specified ie]; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_HasRoleReference">HasRoleReference Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />