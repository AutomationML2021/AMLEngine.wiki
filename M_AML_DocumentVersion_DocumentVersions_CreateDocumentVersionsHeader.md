# DocumentVersions.CreateDocumentVersionsHeader Method 
 

Creates the additional information representing a document versions header and appends it to the AutomationML document.

**Namespace:**&nbsp;<a href="N_AML_DocumentVersion">AML.DocumentVersion</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static XmlNode CreateDocumentVersionsHeader(
	this CAEXFileType myCAEXFile
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateDocumentVersionsHeader ( 
	myCAEXFile As CAEXFileType
) As XmlNode
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static XmlNode^ CreateDocumentVersionsHeader(
	CAEXFileType^ myCAEXFile
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static XmlNode CreateDocumentVersionsHeader(
	CAEXFileType myCAEXFile
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The caex file of the AutomationML document.</dd></dl>

#### Return Value
Type: XmlNode<br />XmlNode.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_DocumentVersion_DocumentVersions">DocumentVersions Class</a><br /><a href="N_AML_DocumentVersion">AML.DocumentVersion Namespace</a><br />