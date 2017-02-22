# AutomationMLInterfaceClassLib.IsAutomationMLBaseInterface Method 
 

Determines whether the specified interface class is derived from the AutomationMLBase interface class. The method can resolve alias references anywhere in the inheritance hierarchy.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsAutomationMLBaseInterface(
	this InterfaceClassType interfaceClass
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsAutomationMLBaseInterface ( 
	interfaceClass As InterfaceClassType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsAutomationMLBaseInterface(
	InterfaceClassType^ interfaceClass
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsAutomationMLBaseInterface(
	InterfaceClassType interfaceClass
)
```


#### Parameters
&nbsp;<dl><dt>interfaceClass</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The interface class.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if an inheritance relation could be resolved; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_AutomationMLInterfaceClassLib">AutomationMLInterfaceClassLib Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />