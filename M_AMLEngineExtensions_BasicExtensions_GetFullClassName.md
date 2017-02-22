# BasicExtensions.GetFullClassName Method (InterfaceClassType)
 

Returns the full class name of the given external interface.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetFullClassName(
	this InterfaceClassType interfaceClass
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetFullClassName ( 
	interfaceClass As InterfaceClassType
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetFullClassName(
	InterfaceClassType^ interfaceClass
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetFullClassName(
	InterfaceClassType interfaceClass
)
```


#### Parameters
&nbsp;<dl><dt>interfaceClass</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />external interface or interface class</dd></dl>

#### Return Value
Type: String<br />name of the referenced InterfaceClass with path information, or an empty string if not available

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_GetFullClassName">GetFullClassName Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />