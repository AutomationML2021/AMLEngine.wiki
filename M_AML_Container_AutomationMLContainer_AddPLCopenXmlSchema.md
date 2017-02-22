# AutomationMLContainer.AddPLCopenXmlSchema Method (Stream, Uri)
 

Adds a PLCopenXml schema part from a stream resource to the package and creates a package - part relationship of type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_PLCopenXmlSchema">PLCopenXmlSchema</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddPLCopenXmlSchema(
	Stream inStream,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddPLCopenXmlSchema ( 
	inStream As Stream,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddPLCopenXmlSchema(
	Stream^ inStream, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddPLCopenXmlSchema(
	Stream inStream,
	Uri partUri
)
```


#### Parameters
&nbsp;<dl><dt>inStream</dt><dd>Type: System.IO.Stream<br />collada file stream</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd></dl>

#### Return Value
Type: PackagePart<br />added part

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddPLCopenXmlSchema">AddPLCopenXmlSchema Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />