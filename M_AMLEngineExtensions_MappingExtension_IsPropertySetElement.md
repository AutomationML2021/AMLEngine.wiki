# MappingExtension.IsPropertySetElement Method 
 

An InternalElement is checked, whether its required role is derived from the AutomationML PropertySet RoleClass. This RoleClass is identified via its Path which should be <a href="F_AMLEngineExtensions_MappingExtension_AutomationMLPropertySetRoleClassReference">AutomationMLPropertySetRoleClassReference</a>

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsPropertySetElement(
	this InternalElementType internalElement
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsPropertySetElement ( 
	internalElement As InternalElementType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsPropertySetElement(
	InternalElementType^ internalElement
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsPropertySetElement(
	InternalElementType internalElement
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />An Internal Element</dd></dl>

#### Return Value
Type: Boolean<br />true, if the Internal Elements required Role is derived from the AutomationML BaseRoleClass "PropertySet"; false otherwise

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />