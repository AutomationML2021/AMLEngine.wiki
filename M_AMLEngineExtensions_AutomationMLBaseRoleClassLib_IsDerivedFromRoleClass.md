# AutomationMLBaseRoleClassLib.IsDerivedFromRoleClass Method 
 

Determines whether the specified role reference defines an inheritance relation from the role, uniquely identifyable by the given role class path. The role class path may contain an alias.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsDerivedFromRoleClass(
	this IObjectWithRoleReference roleReference,
	string roleClassPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsDerivedFromRoleClass ( 
	roleReference As IObjectWithRoleReference,
	roleClassPath As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsDerivedFromRoleClass(
	IObjectWithRoleReference^ roleReference, 
	String^ roleClassPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsDerivedFromRoleClass(
	IObjectWithRoleReference roleReference,
	String roleClassPath
)
```


#### Parameters
&nbsp;<dl><dt>roleReference</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithRoleReference">CAEX_ClassModel.IObjectWithRoleReference</a><br />The role reference - this is a supported role class or a role requirement.</dd><dt>roleClassPath</dt><dd>Type: System.String<br />A classpath of a base role, which is tested for a possible inheritance relation to the specified role reference.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if an inheritance relation is resolved; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_IObjectWithRoleReference">IObjectWithRoleReference</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_AutomationMLBaseRoleClassLib">AutomationMLBaseRoleClassLib Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />