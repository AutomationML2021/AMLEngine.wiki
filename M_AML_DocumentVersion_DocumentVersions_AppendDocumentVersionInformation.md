# DocumentVersions.AppendDocumentVersionInformation Method (CAEXFileType, DocumentVersionInformation, String)
 

Appends the provided document version information to the AutomationML document

**Namespace:**&nbsp;<a href="N_AML_DocumentVersion">AML.DocumentVersion</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool AppendDocumentVersionInformation(
	this CAEXFileType myCAEXFile,
	DocumentVersionInformation versionInformation,
	out string error
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AppendDocumentVersionInformation ( 
	myCAEXFile As CAEXFileType,
	versionInformation As DocumentVersionInformation,
	<OutAttribute> ByRef error As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool AppendDocumentVersionInformation(
	CAEXFileType^ myCAEXFile, 
	DocumentVersionInformation^ versionInformation, 
	[OutAttribute] String^% error
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean AppendDocumentVersionInformation(
	CAEXFileType myCAEXFile,
	DocumentVersionInformation versionInformation,
	/** @attribute OutAttribute */ /** @ref */String error
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The caex file of the AutomationML document.</dd><dt>versionInformation</dt><dd>Type: <a href="T_AML_DocumentVersion_DocumentVersionInformation">AML.DocumentVersion.DocumentVersionInformation</a><br />The version information.</dd><dt>error</dt><dd>Type: System.String<br />Out parameter containing error information if the method returns false. Possibles errors are:
&nbsp;<ul><li>No Document Identifier defined</li><li>DocumentVersion to be parsed is null</li><li>Negative value in version string</li><li>Bad number of components in version string</li><li>Non-integer value in version string</li><li>Number out of range in version string</li></ul></dd></dl>

#### Return Value
Type: Boolean<br />true if the version information could be added, false otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_DocumentVersion_DocumentVersions">DocumentVersions Class</a><br /><a href="Overload_AML_DocumentVersion_DocumentVersions_AppendDocumentVersionInformation">AppendDocumentVersionInformation Overload</a><br /><a href="N_AML_DocumentVersion">AML.DocumentVersion Namespace</a><br />