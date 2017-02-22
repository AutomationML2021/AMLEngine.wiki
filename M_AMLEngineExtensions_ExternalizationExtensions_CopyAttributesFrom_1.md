# ExternalizationExtensions.CopyAttributesFrom Method (InternalElementType, InternalElementType, Boolean)
 

copies all attribute of a given InternalElement to the calling InternalElement including childs to another object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void CopyAttributesFrom(
	this InternalElementType newIE,
	InternalElementType oldIE,
	bool includingValues
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub CopyAttributesFrom ( 
	newIE As InternalElementType,
	oldIE As InternalElementType,
	includingValues As Boolean
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void CopyAttributesFrom(
	InternalElementType^ newIE, 
	InternalElementType^ oldIE, 
	bool includingValues
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void CopyAttributesFrom(
	InternalElementType newIE,
	InternalElementType oldIE,
	boolean includingValues
)
```


#### Parameters
&nbsp;<dl><dt>newIE</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />the target InternalElement</dd><dt>oldIE</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />the source InternalElement</dd><dt>includingValues</dt><dd>Type: System.Boolean<br />true if the copy process should include the attrite values, not recommended for classes</dd></dl>

#### Return Value
Type: <br />nothing

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom">CopyAttributesFrom Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />