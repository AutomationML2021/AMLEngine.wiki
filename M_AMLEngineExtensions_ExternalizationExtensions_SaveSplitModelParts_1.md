# ExternalizationExtensions.SaveSplitModelParts Method (CAEXDocument, String, Boolean, Boolean, List(String))
 

Split a model at defined split points, insert the appropriate ExternalReferences and proxy objects, save each of the parts split off and the remainder separately to file, and re-merge the parts split off for further processing as a whole, removing unneeded ExternalReferences again.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool SaveSplitModelParts(
	this CAEXDocument doc,
	string filePath,
	bool saveLibraries,
	bool prettyPrint,
	List<string> otherAMLFilesToCheckForConsistencies
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SaveSplitModelParts ( 
	doc As CAEXDocument,
	filePath As String,
	saveLibraries As Boolean,
	prettyPrint As Boolean,
	otherAMLFilesToCheckForConsistencies As List(Of String)
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool SaveSplitModelParts(
	CAEXDocument^ doc, 
	String^ filePath, 
	bool saveLibraries, 
	bool prettyPrint, 
	List<String^>^ otherAMLFilesToCheckForConsistencies
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean SaveSplitModelParts(
	CAEXDocument doc,
	String filePath,
	boolean saveLibraries,
	boolean prettyPrint,
	List<String> otherAMLFilesToCheckForConsistencies
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />(this) The document to split into parts.</dd><dt>filePath</dt><dd>Type: System.String<br />The path where to store the remainder after splitting off at defined split points.</dd><dt>saveLibraries</dt><dd>Type: System.Boolean<br />If true, libraries that have split points defined will be split off and saved, too.</dd><dt>prettyPrint</dt><dd>Type: System.Boolean<br />If true, indent the XML output.</dd><dt>otherAMLFilesToCheckForConsistencies</dt><dd>Type: System.Collections.Generic.List(String)<br />Stringlist of other CAEX files that shall be included into the merge procedure.</dd></dl>

#### Return Value
Type: Boolean<br />True iff not an error.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_SaveSplitModelParts">SaveSplitModelParts Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />