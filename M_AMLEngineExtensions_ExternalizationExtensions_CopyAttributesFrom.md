# ExternalizationExtensions.CopyAttributesFrom Method (InterfaceClassType, InterfaceClassType, Boolean)
 

copies all attribute and nested attributes of a given InterfaceClass to the calling InterfaceClass to another object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void CopyAttributesFrom(
	this InterfaceClassType newInterfaceClassType,
	InterfaceClassType oldInterfaceClassType,
	bool includingValues
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub CopyAttributesFrom ( 
	newInterfaceClassType As InterfaceClassType,
	oldInterfaceClassType As InterfaceClassType,
	includingValues As Boolean
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void CopyAttributesFrom(
	InterfaceClassType^ newInterfaceClassType, 
	InterfaceClassType^ oldInterfaceClassType, 
	bool includingValues
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void CopyAttributesFrom(
	InterfaceClassType newInterfaceClassType,
	InterfaceClassType oldInterfaceClassType,
	boolean includingValues
)
```


#### Parameters
&nbsp;<dl><dt>newInterfaceClassType</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />the target InterfaceClassType</dd><dt>oldInterfaceClassType</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />the source InterfaceClassType</dd><dt>includingValues</dt><dd>Type: System.Boolean<br />true if the copy process should include the attrite values, not recommended for classes</dd></dl>

#### Return Value
Type: <br />nothing

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom">CopyAttributesFrom Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />