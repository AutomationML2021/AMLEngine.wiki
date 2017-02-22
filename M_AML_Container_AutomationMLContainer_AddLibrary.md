# AutomationMLContainer.AddLibrary Method (PackagePart, Stream, Uri)
 

Adds a library from a stream resource to the package and creates relationships to the package and to the part containing the root document using the relationship type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_Library">Library</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddLibrary(
	PackagePart rootDocument,
	Stream inStream,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddLibrary ( 
	rootDocument As PackagePart,
	inStream As Stream,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddLibrary(
	PackagePart^ rootDocument, 
	Stream^ inStream, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddLibrary(
	PackagePart rootDocument,
	Stream inStream,
	Uri partUri
)
```


#### Parameters
&nbsp;<dl><dt>rootDocument</dt><dd>Type: System.IO.Packaging.PackagePart<br />package part, containing the parent root document</dd><dt>inStream</dt><dd>Type: System.IO.Stream<br />library stream</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd></dl>

#### Return Value
Type: PackagePart<br />added part

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddLibrary">AddLibrary Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />