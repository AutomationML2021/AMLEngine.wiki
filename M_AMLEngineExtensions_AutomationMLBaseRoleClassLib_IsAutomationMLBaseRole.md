# AutomationMLBaseRoleClassLib.IsAutomationMLBaseRole Method 
 

Determines whether the specified role reference defines an inheritance relation from the AutomationMLBaseRole RoleClass

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsAutomationMLBaseRole(
	this IObjectWithRoleReference role
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsAutomationMLBaseRole ( 
	role As IObjectWithRoleReference
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsAutomationMLBaseRole(
	IObjectWithRoleReference^ role
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsAutomationMLBaseRole(
	IObjectWithRoleReference role
)
```


#### Parameters
&nbsp;<dl><dt>role</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithRoleReference">CAEX_ClassModel.IObjectWithRoleReference</a><br />The role.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if an inheritance relation is resolved; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithRoleReference">IObjectWithRoleReference</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_AutomationMLBaseRoleClassLib">AutomationMLBaseRoleClassLib Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />