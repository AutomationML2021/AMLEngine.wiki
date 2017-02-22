# ExternalizationExtensions.Merge Method (String, IEnumerable(String), List(String))
 

Merge an aml document with a set of other documents. Resolves mirror objects, imports libraries and cleans up the external references

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool Merge(
	string rootDocPath,
	IEnumerable<string> amlFilePathsToMerge,
	ref List<string> MergeComments
)
```

**VB**<br />
``` VB
Public Shared Function Merge ( 
	rootDocPath As String,
	amlFilePathsToMerge As IEnumerable(Of String),
	ByRef MergeComments As List(Of String)
) As Boolean
```

**C++**<br />
``` C++
public:
static bool Merge(
	String^ rootDocPath, 
	IEnumerable<String^>^ amlFilePathsToMerge, 
	List<String^>^% MergeComments
)
```

**J#**<br />
``` J#
public static boolean Merge(
	String rootDocPath,
	IEnumerable<String> amlFilePathsToMerge,
	/** @ref */List<String> MergeComments
)
```


#### Parameters
&nbsp;<dl><dt>rootDocPath</dt><dd>Type: System.String<br />The root document as the target for the merge</dd><dt>amlFilePathsToMerge</dt><dd>Type: System.Collections.Generic.IEnumerable(String)<br />The absolute file paths to the parts to merge into the root document</dd><dt>MergeComments</dt><dd>Type: System.Collections.Generic.List(String)<br />List of merge results and comments.</dd></dl>

#### Return Value
Type: Boolean<br />True if there was something to merge.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_Merge">Merge Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />