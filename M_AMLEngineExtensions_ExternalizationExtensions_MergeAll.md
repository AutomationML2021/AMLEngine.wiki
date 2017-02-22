# ExternalizationExtensions.MergeAll Method (CAEXDocument, String, List(String))
 

Takes one aml document, resolves the external references, merges them into one and makes it self sufficient.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool MergeAll(
	CAEXDocument doc,
	string rootDocPath,
	ref List<string> MergeComments
)
```

**VB**<br />
``` VB
Public Shared Function MergeAll ( 
	doc As CAEXDocument,
	rootDocPath As String,
	ByRef MergeComments As List(Of String)
) As Boolean
```

**C++**<br />
``` C++
public:
static bool MergeAll(
	CAEXDocument^ doc, 
	String^ rootDocPath, 
	List<String^>^% MergeComments
)
```

**J#**<br />
``` J#
public static boolean MergeAll(
	CAEXDocument doc,
	String rootDocPath,
	/** @ref */List<String> MergeComments
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />the CAEXDocument</dd><dt>rootDocPath</dt><dd>Type: System.String<br />a string with a root doc path</dd><dt>MergeComments</dt><dd>Type: System.Collections.Generic.List(String)<br />List of merge results and comments.</dd></dl>

#### Return Value
Type: Boolean<br />True if there was something to merge.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_MergeAll">MergeAll Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />