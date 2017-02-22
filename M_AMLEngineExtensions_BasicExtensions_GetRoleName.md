# BasicExtensions.GetRoleName Method 
 

Gets the role name of the given internal element.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void GetRoleName(
	this InternalElementType IE,
	out string RefBaseRoleClassPath,
	out string RoleName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub GetRoleName ( 
	IE As InternalElementType,
	<OutAttribute> ByRef RefBaseRoleClassPath As String,
	<OutAttribute> ByRef RoleName As String
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void GetRoleName(
	InternalElementType^ IE, 
	[OutAttribute] String^% RefBaseRoleClassPath, 
	[OutAttribute] String^% RoleName
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void GetRoleName(
	InternalElementType IE,
	/** @attribute OutAttribute */ /** @ref */String RefBaseRoleClassPath,
	/** @attribute OutAttribute */ /** @ref */String RoleName
)
```


#### Parameters
&nbsp;<dl><dt>IE</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />internal element</dd><dt>RefBaseRoleClassPath</dt><dd>Type: System.String<br />role path (out)</dd><dt>RoleName</dt><dd>Type: System.String<br />role name (out)</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />