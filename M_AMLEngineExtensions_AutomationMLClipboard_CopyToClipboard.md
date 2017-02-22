# AutomationMLClipboard.CopyToClipboard Method 
 

Copies the XML node's outer xml text to the clipboard. The Data format string is set to "CAEX".

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void CopyToClipboard(
	this CAEXBasicObject caex
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub CopyToClipboard ( 
	caex As CAEXBasicObject
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void CopyToClipboard(
	CAEXBasicObject^ caex
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void CopyToClipboard(
	CAEXBasicObject caex
)
```


#### Parameters
&nbsp;<dl><dt>caex</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The caex object, which node is copied.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_AutomationMLClipboard">AutomationMLClipboard Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />