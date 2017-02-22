# BasicExtensions.RoleReference Method 
 

returns the role reference if it is present in the RoleRequirements or the SupportedRoleClasses of the given internal element.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IObjectWithRoleReference RoleReference(
	this InternalElementType IE,
	string RefBaseRoleClassPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RoleReference ( 
	IE As InternalElementType,
	RefBaseRoleClassPath As String
) As IObjectWithRoleReference
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IObjectWithRoleReference^ RoleReference(
	InternalElementType^ IE, 
	String^ RefBaseRoleClassPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IObjectWithRoleReference RoleReference(
	InternalElementType IE,
	String RefBaseRoleClassPath
)
```


#### Parameters
&nbsp;<dl><dt>IE</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />internal element</dd><dt>RefBaseRoleClassPath</dt><dd>Type: System.String<br />role path (out)</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_IObjectWithRoleReference">IObjectWithRoleReference</a><br />`true` if [has role reference] [the specified ie]; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />