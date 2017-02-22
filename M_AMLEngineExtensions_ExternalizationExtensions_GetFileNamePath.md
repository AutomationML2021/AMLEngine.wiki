# ExternalizationExtensions.GetFileNamePath Method 
 

Retrieves the file name including full path out of the CAEX document.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetFileNamePath(
	this CAEXDocument doc
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetFileNamePath ( 
	doc As CAEXDocument
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetFileNamePath(
	CAEXDocument^ doc
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetFileNamePath(
	CAEXDocument doc
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />a CAEXDocument</dd></dl>

#### Return Value
Type: String<br />the file name including full path of the CAEX document

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />