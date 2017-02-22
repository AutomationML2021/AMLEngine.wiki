# ExternalizationExtensions.AllReferencedPaths Method 
 

get all paths from all external references and the referenced documents

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> AllReferencedPaths(
	string rootPath,
	ref List<string> MergeComments
)
```

**VB**<br />
``` VB
Public Shared Function AllReferencedPaths ( 
	rootPath As String,
	ByRef MergeComments As List(Of String)
) As IEnumerable(Of String)
```

**C++**<br />
``` C++
public:
static IEnumerable<String^>^ AllReferencedPaths(
	String^ rootPath, 
	List<String^>^% MergeComments
)
```

**J#**<br />
``` J#
public static IEnumerable<String> AllReferencedPaths(
	String rootPath,
	/** @ref */List<String> MergeComments
)
```


#### Parameters
&nbsp;<dl><dt>rootPath</dt><dd>Type: System.String<br />a string with a root path</dd><dt>MergeComments</dt><dd>Type: System.Collections.Generic.List(String)<br />List of merge results and comments.</dd></dl>

#### Return Value
Type: IEnumerable(String)<br />an Enmeration with all reference pathes

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />