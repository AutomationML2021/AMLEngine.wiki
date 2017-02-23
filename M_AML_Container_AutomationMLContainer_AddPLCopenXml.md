# AutomationMLContainer.AddPLCopenXml Method (PackagePart, Stream, Uri)
 

Adds a PLCopenXml part read from a stream resource to the package and creates relationships to the package and to the package part containing the root document using the relationship type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_PLCopenXml">PLCopenXml</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public PackagePart AddPLCopenXml(
	PackagePart rootDocument,
	Stream inStream,
	Uri partUri
)
```

**C++**<br />
``` C++
public:
PackagePart^ AddPLCopenXml(
	PackagePart^ rootDocument, 
	Stream^ inStream, 
	Uri^ partUri
)
```


#### Parameters
&nbsp;<dl><dt>rootDocument</dt><dd>Type: System.IO.Packaging.PackagePart<br />package part, containing the parent root document</dd><dt>inStream</dt><dd>Type: System.IO.Stream<br />PLCopenXml stream</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd></dl>

#### Return Value
Type: PackagePart<br />added part

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddPLCopenXml">AddPLCopenXml Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />