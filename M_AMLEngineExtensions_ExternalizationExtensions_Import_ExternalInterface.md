# ExternalizationExtensions.Import_ExternalInterface Method 
 

Importing an ExternalInterface from another document context. Unlike method Insert_ExternalInterface(..) ExternalInterfaces that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InterfaceClassType Import_ExternalInterface(
	this InternalElementType ie,
	InterfaceClassType interfaceElem
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Import_ExternalInterface ( 
	ie As InternalElementType,
	interfaceElem As InterfaceClassType
) As InterfaceClassType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InterfaceClassType^ Import_ExternalInterface(
	InternalElementType^ ie, 
	InterfaceClassType^ interfaceElem
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InterfaceClassType Import_ExternalInterface(
	InternalElementType ie,
	InterfaceClassType interfaceElem
)
```


#### Parameters
&nbsp;<dl><dt>ie</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElementType (this) to import to.</dd><dt>interfaceElem</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The Interface to import.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a><br />InterfaceClassType.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />