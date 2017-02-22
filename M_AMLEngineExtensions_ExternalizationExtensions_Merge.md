# ExternalizationExtensions.Merge Method (CAEXDocument, List(String))
 

Tries to get the absolute path of an CAEX doc and than merges all referenced AMLs into one. The path is examined by looking at 1. The xml document properties 2. The CAEXFile - FileName attribute

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool Merge(
	this CAEXDocument doc,
	ref List<string> MergeComments
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Merge ( 
	doc As CAEXDocument,
	ByRef MergeComments As List(Of String)
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool Merge(
	CAEXDocument^ doc, 
	List<String^>^% MergeComments
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean Merge(
	CAEXDocument doc,
	/** @ref */List<String> MergeComments
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />a CAEXDocument</dd><dt>MergeComments</dt><dd>Type: System.Collections.Generic.List(String)<br />List of merge results and comments.</dd></dl>

#### Return Value
Type: Boolean<br />True if there was something to merge, false if not.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Can not get absolute file name</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_Merge">Merge Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />