# ActionExtensions.ForEachInterfaceClassLib Method 
 

perform an action on each InterfaceClassLib in the CaexFile

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void ForEachInterfaceClassLib(
	this CAEXFileType caexFile,
	Action<InterfaceClassLibType> action
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ForEachInterfaceClassLib ( 
	caexFile As CAEXFileType,
	action As Action(Of InterfaceClassLibType)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void ForEachInterfaceClassLib(
	CAEXFileType^ caexFile, 
	Action<InterfaceClassLibType^>^ action
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void ForEachInterfaceClassLib(
	CAEXFileType caexFile,
	Action<InterfaceClassLibType> action
)
```


#### Parameters
&nbsp;<dl><dt>caexFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the caexFile</dd><dt>action</dt><dd>Type: System.Action(<a href="T_CAEX_ClassModel_InterfaceClassLibType">InterfaceClassLibType</a>)<br />the action</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />