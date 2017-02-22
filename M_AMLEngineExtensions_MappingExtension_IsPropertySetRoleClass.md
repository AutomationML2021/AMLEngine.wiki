# MappingExtension.IsPropertySetRoleClass Method 
 

This Methods tests. if a role class is derived from the AutomationMLBaseRoleClass - PropertySet.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsPropertySetRoleClass(
	this RoleFamilyType roleClass
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsPropertySetRoleClass ( 
	roleClass As RoleFamilyType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsPropertySetRoleClass(
	RoleFamilyType^ roleClass
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsPropertySetRoleClass(
	RoleFamilyType roleClass
)
```


#### Parameters
&nbsp;<dl><dt>roleClass</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleFamilyType">CAEX_ClassModel.RoleFamilyType</a><br />Testcandidate role Class</dd></dl>

#### Return Value
Type: Boolean<br />true, if it is a PropertySet

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />