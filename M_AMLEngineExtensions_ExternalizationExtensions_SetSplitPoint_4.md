# ExternalizationExtensions.SetSplitPoint Method (SystemUnitClassLibType, String, String)
 

Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool SetSplitPoint(
	this SystemUnitClassLibType SUCL,
	string filePath,
	string alias
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SetSplitPoint ( 
	SUCL As SystemUnitClassLibType,
	filePath As String,
	alias As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool SetSplitPoint(
	SystemUnitClassLibType^ SUCL, 
	String^ filePath, 
	String^ alias
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean SetSplitPoint(
	SystemUnitClassLibType SUCL,
	String filePath,
	String alias
)
```


#### Parameters
&nbsp;<dl><dt>SUCL</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassLibType">CAEX_ClassModel.SystemUnitClassLibType</a><br />(this) The SystemUnitClassLib defining the split point.</dd><dt>filePath</dt><dd>Type: System.String<br />The path where to store the objects at and below the split point.</dd><dt>alias</dt><dd>Type: System.String<br />The alias to use for references into the part split off.</dd></dl>

#### Return Value
Type: Boolean<br />True if not an error.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassLibType">SystemUnitClassLibType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint">SetSplitPoint Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />