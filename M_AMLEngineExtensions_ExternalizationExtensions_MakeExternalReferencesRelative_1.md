# ExternalizationExtensions.MakeExternalReferencesRelative Method (CAEXDocument, String)
 

makes all absolute pathes of external reference relative

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void MakeExternalReferencesRelative(
	this CAEXDocument doc,
	string docPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub MakeExternalReferencesRelative ( 
	doc As CAEXDocument,
	docPath As String
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void MakeExternalReferencesRelative(
	CAEXDocument^ doc, 
	String^ docPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void MakeExternalReferencesRelative(
	CAEXDocument doc,
	String docPath
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />the CAEXDocument</dd><dt>docPath</dt><dd>Type: System.String<br />the document path</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Unable to get the documents path</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_MakeExternalReferencesRelative">MakeExternalReferencesRelative Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />