# BasicExtensions.HasColladaInterface Method 
 

Determines whether the specified systemUnitClass has a collada interface.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool HasColladaInterface(
	this SystemUnitClassType suc
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasColladaInterface ( 
	suc As SystemUnitClassType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool HasColladaInterface(
	SystemUnitClassType^ suc
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean HasColladaInterface(
	SystemUnitClassType suc
)
```


#### Parameters
&nbsp;<dl><dt>suc</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The suc.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if [has collada representation interface] [the specified suc]; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />