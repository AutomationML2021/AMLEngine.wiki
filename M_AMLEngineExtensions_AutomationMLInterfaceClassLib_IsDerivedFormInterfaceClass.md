# AutomationMLInterfaceClassLib.IsDerivedFormInterfaceClass Method 
 

Determines whether the specified interface class has an inheritance relation from the interface class, uniquely identifyable by the given interface class path. The interface class path may contain an alias.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsDerivedFormInterfaceClass(
	this InterfaceClassType interfaceClass,
	string interfaceClassPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsDerivedFormInterfaceClass ( 
	interfaceClass As InterfaceClassType,
	interfaceClassPath As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsDerivedFormInterfaceClass(
	InterfaceClassType^ interfaceClass, 
	String^ interfaceClassPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsDerivedFormInterfaceClass(
	InterfaceClassType interfaceClass,
	String interfaceClassPath
)
```


#### Parameters
&nbsp;<dl><dt>interfaceClass</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The interface class.</dd><dt>interfaceClassPath</dt><dd>Type: System.String<br />Class path of a base interface class which is tested for a inheritance relation to the specified interface class, which is the more specific class in this relation.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if an inheritance relation is resolved; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_AutomationMLInterfaceClassLib">AutomationMLInterfaceClassLib Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />