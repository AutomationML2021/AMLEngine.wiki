# ActionExtensions.ForEachSystemUnitClassLib Method 
 

perform an action on each SystemUnitClassLib in the CaexFile

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void ForEachSystemUnitClassLib(
	this CAEXFileType caexFile,
	Action<SystemUnitClassLibType> action
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ForEachSystemUnitClassLib ( 
	caexFile As CAEXFileType,
	action As Action(Of SystemUnitClassLibType)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void ForEachSystemUnitClassLib(
	CAEXFileType^ caexFile, 
	Action<SystemUnitClassLibType^>^ action
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void ForEachSystemUnitClassLib(
	CAEXFileType caexFile,
	Action<SystemUnitClassLibType> action
)
```


#### Parameters
&nbsp;<dl><dt>caexFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the CaexFile</dd><dt>action</dt><dd>Type: System.Action(<a href="T_CAEX_ClassModel_SystemUnitClassLibType">SystemUnitClassLibType</a>)<br />the action</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />