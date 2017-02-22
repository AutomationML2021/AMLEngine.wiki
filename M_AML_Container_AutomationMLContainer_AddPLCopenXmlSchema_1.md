# AutomationMLContainer.AddPLCopenXmlSchema Method (String, Uri)
 

Adds a PLCopenXml schema file to the package and creates a package - part relationship of type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_PLCopenXmlSchema">PLCopenXmlSchema</a> to the package.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddPLCopenXmlSchema(
	string fileName,
	Uri partUri
)
```

**VB**<br />
``` VB
Public Function AddPLCopenXmlSchema ( 
	fileName As String,
	partUri As Uri
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddPLCopenXmlSchema(
	String^ fileName, 
	Uri^ partUri
)
```

**J#**<br />
``` J#
public PackagePart AddPLCopenXmlSchema(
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
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddPLCopenXmlSchema">AddPLCopenXmlSchema Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />