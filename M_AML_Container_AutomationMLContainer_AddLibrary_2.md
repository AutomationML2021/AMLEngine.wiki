# AutomationMLContainer.AddLibrary Method (String, Uri)
 

Adds a library file to the package and creates a package - part relationship of type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_Library">Library</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddLibrary(
	string fileName,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddLibrary ( 
	fileName As String,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddLibrary(
	String^ fileName, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddLibrary(
	String fileName,
	Uri partUri
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: System.String<br />full name of the file which should be added</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd></dl>

#### Return Value
Type: PackagePart<br />added part

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddLibrary">AddLibrary Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />