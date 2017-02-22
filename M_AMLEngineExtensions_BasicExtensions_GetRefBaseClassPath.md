# BasicExtensions.GetRefBaseClassPath Method (InterfaceClassType)
 

Get the RefBaseClassPath of the given external interface.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetRefBaseClassPath(
	this InterfaceClassType IC
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetRefBaseClassPath ( 
	IC As InterfaceClassType
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetRefBaseClassPath(
	InterfaceClassType^ IC
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetRefBaseClassPath(
	InterfaceClassType IC
)
```


#### Parameters
&nbsp;<dl><dt>IC</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />Interface Class</dd></dl>

#### Return Value
Type: String<br />name of the referenced InterfaceClass wit path information, or an empty string if not available

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_GetRefBaseClassPath">GetRefBaseClassPath Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />