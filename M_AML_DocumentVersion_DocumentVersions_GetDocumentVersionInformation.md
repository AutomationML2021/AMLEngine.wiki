# DocumentVersions.GetDocumentVersionInformation Method 
 

This function returns the DocumentVersion Information from the AutomationML document with the specified document Identifier, otherwise null.

**Namespace:**&nbsp;<a href="N_AML_DocumentVersion">AML.DocumentVersion</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static DocumentVersionInformation GetDocumentVersionInformation(
	this CAEXFileType myCAEXFile,
	string documentIdentifier
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetDocumentVersionInformation ( 
	myCAEXFile As CAEXFileType,
	documentIdentifier As String
) As DocumentVersionInformation
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static DocumentVersionInformation^ GetDocumentVersionInformation(
	CAEXFileType^ myCAEXFile, 
	String^ documentIdentifier
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static DocumentVersionInformation GetDocumentVersionInformation(
	CAEXFileType myCAEXFile,
	String documentIdentifier
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />this CAEX file of the AutomationML document.</dd><dt>documentIdentifier</dt><dd>Type: System.String<br />the Document Identifier</dd></dl>

#### Return Value
Type: <a href="T_AML_DocumentVersion_DocumentVersionInformation">DocumentVersionInformation</a><br />This function returns the DocumentVersion - Information corresponding to the document Identifier, otherwise null.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_DocumentVersion_DocumentVersions">DocumentVersions Class</a><br /><a href="N_AML_DocumentVersion">AML.DocumentVersion Namespace</a><br />