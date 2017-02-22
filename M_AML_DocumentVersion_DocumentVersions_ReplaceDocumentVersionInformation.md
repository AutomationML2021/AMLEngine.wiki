# DocumentVersions.ReplaceDocumentVersionInformation Method 
 

This function replaces any existing DocumentVersion information corresponding to the identical oldDocumentID with the provided new DocumentVersion information.

**Namespace:**&nbsp;<a href="N_AML_DocumentVersion">AML.DocumentVersion</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool ReplaceDocumentVersionInformation(
	this CAEXFileType myCAEXFile,
	string oldDocumentID,
	DocumentVersionInformation newDocumentVersionInformation,
	out string error
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ReplaceDocumentVersionInformation ( 
	myCAEXFile As CAEXFileType,
	oldDocumentID As String,
	newDocumentVersionInformation As DocumentVersionInformation,
	<OutAttribute> ByRef error As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool ReplaceDocumentVersionInformation(
	CAEXFileType^ myCAEXFile, 
	String^ oldDocumentID, 
	DocumentVersionInformation^ newDocumentVersionInformation, 
	[OutAttribute] String^% error
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean ReplaceDocumentVersionInformation(
	CAEXFileType myCAEXFile,
	String oldDocumentID,
	DocumentVersionInformation newDocumentVersionInformation,
	/** @attribute OutAttribute */ /** @ref */String error
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The caex file of the AutomationML document.</dd><dt>oldDocumentID</dt><dd>Type: System.String<br />Document identifier of the old DocumentVersion information</dd><dt>newDocumentVersionInformation</dt><dd>Type: <a href="T_AML_DocumentVersion_DocumentVersionInformation">AML.DocumentVersion.DocumentVersionInformation</a><br />substitute for the old version of DocumentVersion information</dd><dt>error</dt><dd>Type: System.String<br />error information if provided values are invalid</dd></dl>

#### Return Value
Type: Boolean<br />true if succeeded, false if DocumentVersion information coressponding to the oldDocumentID is not found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_DocumentVersion_DocumentVersions">DocumentVersions Class</a><br /><a href="N_AML_DocumentVersion">AML.DocumentVersion Namespace</a><br />