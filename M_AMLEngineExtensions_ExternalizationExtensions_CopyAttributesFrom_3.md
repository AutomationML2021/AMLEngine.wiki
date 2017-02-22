# ExternalizationExtensions.CopyAttributesFrom Method (SystemUnitClassType, SystemUnitClassType, Boolean)
 

copies all attribute including nested attributes of a given SystemUnitClass to the calling SystemUnitClass to another object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void CopyAttributesFrom(
	this SystemUnitClassType newSUC,
	SystemUnitClassType oldSUC,
	bool includingValues
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub CopyAttributesFrom ( 
	newSUC As SystemUnitClassType,
	oldSUC As SystemUnitClassType,
	includingValues As Boolean
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void CopyAttributesFrom(
	SystemUnitClassType^ newSUC, 
	SystemUnitClassType^ oldSUC, 
	bool includingValues
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void CopyAttributesFrom(
	SystemUnitClassType newSUC,
	SystemUnitClassType oldSUC,
	boolean includingValues
)
```


#### Parameters
&nbsp;<dl><dt>newSUC</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />the target SystemUnitClass</dd><dt>oldSUC</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />the source SystemUnitClass</dd><dt>includingValues</dt><dd>Type: System.Boolean<br />true if the copy process should include the attrite values, not recommended for classes</dd></dl>

#### Return Value
Type: <br />nothing

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom">CopyAttributesFrom Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />