# AMLContainerExtension.CreateAMLSelfContainingContainerWithAllReferencesResolved Method 
 

Creates an AutomationML self containing container <a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a> for the specified document. The document is used as the root part of the container. The container will contain all documents, which are referenced from the specified aml document. Referenced documents are retrieved from external references and external interfaces, which have a RefUri Attribute. All RefUri Attributes in the document are changed to relative uris. The relative uris are made relative to the specified containerPath.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static AutomationMLContainer CreateAMLSelfContainingContainerWithAllReferencesResolved(
	this CAEXDocument document,
	string containerPath,
	Func<string, string, Stream> GetReferencedData = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateAMLSelfContainingContainerWithAllReferencesResolved ( 
	document As CAEXDocument,
	containerPath As String,
	Optional GetReferencedData As Func(Of String, String, Stream) = Nothing
) As AutomationMLContainer
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static AutomationMLContainer^ CreateAMLSelfContainingContainerWithAllReferencesResolved(
	CAEXDocument^ document, 
	String^ containerPath, 
	Func<String^, String^, Stream^>^ GetReferencedData = nullptr
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static AutomationMLContainer CreateAMLSelfContainingContainerWithAllReferencesResolved(
	CAEXDocument document,
	String containerPath,
	Func<String, String, Stream> GetReferencedData = null
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />The aml document used as the root part of the aml container.</dd><dt>containerPath</dt><dd>Type: System.String<br />The container path.</dd><dt>GetReferencedData (Optional)</dt><dd>Type: System.Func(String, String, Stream)<br />Callback function to get a stream for the referenced data. If no Function is provided, the data is tried to read from a file using the defined uri. The GetReferenceData is called with the Uri-Attribute Value (RefURI Attribute) of the referenced external document. If the uri contains a fragment, only the unfragmented part is used. The second parameter is set to the changed relative path of the reference.</dd></dl>

#### Return Value
Type: <a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a><br />The created AutomationMLContainer.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>containerPath</td></tr><tr><td>ArgumentException</td><td /></tr></table>

## Remarks
The container is already closed, when it is returned, but not disposed.

## See Also


#### Reference
<a href="T_AML_Container_AMLContainerExtension">AMLContainerExtension Class</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />