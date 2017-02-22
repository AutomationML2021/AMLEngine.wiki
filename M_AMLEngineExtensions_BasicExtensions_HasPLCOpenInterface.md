# BasicExtensions.HasPLCOpenInterface Method 
 

Determines whether the specified systemUnitClass has a PLCOpen interface.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool HasPLCOpenInterface(
	this SystemUnitClassType suc
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasPLCOpenInterface ( 
	suc As SystemUnitClassType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool HasPLCOpenInterface(
	SystemUnitClassType^ suc
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean HasPLCOpenInterface(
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