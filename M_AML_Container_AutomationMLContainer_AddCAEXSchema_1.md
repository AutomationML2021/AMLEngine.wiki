# AutomationMLContainer.AddCAEXSchema Method (String, Uri)
 

Adds a CAEX schema file to the package and creates a package - part relationship to the package using the relationship type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_CAEXSchema">CAEXSchema</a>

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddCAEXSchema(
	string fileName,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddCAEXSchema ( 
	fileName As String,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddCAEXSchema(
	String^ fileName, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddCAEXSchema(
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
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddCAEXSchema">AddCAEXSchema Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />