# ExternalizationExtensions.SetSplitPoint Method (InternalElementType, String, String)
 

Record a split point for this object. Will be split off and written to file only by SaveSplitModelParts().

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool SetSplitPoint(
	this InternalElementType IE,
	string filePath,
	string alias
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SetSplitPoint ( 
	IE As InternalElementType,
	filePath As String,
	alias As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool SetSplitPoint(
	InternalElementType^ IE, 
	String^ filePath, 
	String^ alias
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean SetSplitPoint(
	InternalElementType IE,
	String filePath,
	String alias
)
```


#### Parameters
&nbsp;<dl><dt>IE</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />(this) The InternalElement defining the split point.</dd><dt>filePath</dt><dd>Type: System.String<br />The path where to store the objects at and below the split point.</dd><dt>alias</dt><dd>Type: System.String<br />The alias to use for references into the part split off.</dd></dl>

#### Return Value
Type: Boolean<br />True if not an error.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint">SetSplitPoint Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />