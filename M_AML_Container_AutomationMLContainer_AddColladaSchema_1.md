# AutomationMLContainer.AddColladaSchema Method (String, Uri)
 

Adds a Collada schema file to the package and creates a package - part relationship to the package using <a href="F_AML_Container_AutomationMLContainer_RelationshipType_ColladaSchema">ColladaSchema</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddColladaSchema(
	string fileName,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddColladaSchema ( 
	fileName As String,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddColladaSchema(
	String^ fileName, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddColladaSchema(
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
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddColladaSchema">AddColladaSchema Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />