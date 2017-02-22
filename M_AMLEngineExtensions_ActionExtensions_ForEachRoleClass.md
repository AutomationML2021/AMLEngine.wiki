# ActionExtensions.ForEachRoleClass Method 
 

perform an action on each RoleClass-Child in the RoleClass

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void ForEachRoleClass(
	this RoleFamilyType roleClass,
	Action<RoleFamilyType> action
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ForEachRoleClass ( 
	roleClass As RoleFamilyType,
	action As Action(Of RoleFamilyType)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void ForEachRoleClass(
	RoleFamilyType^ roleClass, 
	Action<RoleFamilyType^>^ action
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void ForEachRoleClass(
	RoleFamilyType roleClass,
	Action<RoleFamilyType> action
)
```


#### Parameters
&nbsp;<dl><dt>roleClass</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleFamilyType">CAEX_ClassModel.RoleFamilyType</a><br />the RoleClass</dd><dt>action</dt><dd>Type: System.Action(<a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType</a>)<br />the action</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />