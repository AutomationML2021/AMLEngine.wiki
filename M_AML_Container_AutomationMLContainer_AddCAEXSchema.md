# AutomationMLContainer.AddCAEXSchema Method (Stream, Uri)
 

Adds a CAEX schema part retrieved from a stream resource to the package and creates a package - part relationship to the package using the relationship type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_CAEXSchema">CAEXSchema</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddCAEXSchema(
	Stream inStream,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddCAEXSchema ( 
	inStream As Stream,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddCAEXSchema(
	Stream^ inStream, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddCAEXSchema(
	Stream inStream,
	Uri partUri
)
```


#### Parameters
&nbsp;<dl><dt>inStream</dt><dd>Type: System.IO.Stream<br />collada stream</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd></dl>

#### Return Value
Type: PackagePart<br />added part

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddCAEXSchema">AddCAEXSchema Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />