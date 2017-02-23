# AutomationMLContainer.AddColladaSchema Method (Stream, Uri)
 

Adds a Collada schema part from the stream resource to the package and creates a package - part relationship to the package using <a href="F_AML_Container_AutomationMLContainer_RelationshipType_ColladaSchema">ColladaSchema</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public PackagePart AddColladaSchema(
	Stream inStream,
	Uri partUri
)
```

**C++**<br />
``` C++
public:
PackagePart^ AddColladaSchema(
	Stream^ inStream, 
	Uri^ partUri
)
```


#### Parameters
&nbsp;<dl><dt>inStream</dt><dd>Type: System.IO.Stream<br />collada stream</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd></dl>

#### Return Value
Type: PackagePart<br />added part

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddColladaSchema">AddColladaSchema Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />