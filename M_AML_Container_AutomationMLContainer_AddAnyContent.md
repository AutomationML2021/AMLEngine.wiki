# AutomationMLContainer.AddAnyContent Method (PackagePart, Stream, Uri, String)
 

Adds any content from the specified stream resource to the package creating relationships to the package and to the part, containing the root document using the relationship type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_AnyContent">AnyContent</a>.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart AddAnyContent(
	PackagePart rootDocument,
	Stream inStream,
	Uri partUri,
	string mimeType = null
)
```

**VB**<br />
``` VB
Public Function AddAnyContent ( 
	rootDocument As PackagePart,
	inStream As Stream,
	partUri As Uri,
	Optional mimeType As String = Nothing
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ AddAnyContent(
	PackagePart^ rootDocument, 
	Stream^ inStream, 
	Uri^ partUri, 
	String^ mimeType = nullptr
)
```

**J#**<br />
``` J#
public PackagePart AddAnyContent(
	PackagePart rootDocument,
	Stream inStream,
	Uri partUri,
	String mimeType = null
)
```


#### Parameters
&nbsp;<dl><dt>rootDocument</dt><dd>Type: System.IO.Packaging.PackagePart<br />package part, containing the parent root document</dd><dt>inStream</dt><dd>Type: System.IO.Stream<br />any content stream</dd><dt>partUri</dt><dd>Type: System.Uri<br />package internal name of the part</dd><dt>mimeType (Optional)</dt><dd>Type: System.String<br />optional mime type, the default mime type for the relationship is used if empty</dd></dl>

#### Return Value
Type: PackagePart<br />PackagePart.

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer_AddAnyContent">AddAnyContent Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />