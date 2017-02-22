# ExternalReferenceDocumentExtensions.ClassIsDerivedFrom Method (CAEXDocument, String, String)
 

Determines, if the class, specified with the given class path is directly or indirectly (across multiple generations) a descendant of the class, which is uniquely identified with the specified baseClass path. The base class path or the referenced class path may contain alias identifiers. If alias identifiers are present, the method tries to load the externally referenced document. If a referenced document is loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static Nullable<bool> ClassIsDerivedFrom(
	this CAEXDocument document,
	string classPath,
	string baseClassPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ClassIsDerivedFrom ( 
	document As CAEXDocument,
	classPath As String,
	baseClassPath As String
) As Nullable(Of Boolean)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static Nullable<bool> ClassIsDerivedFrom(
	CAEXDocument^ document, 
	String^ classPath, 
	String^ baseClassPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static Nullable<boolean> ClassIsDerivedFrom(
	CAEXDocument document,
	String classPath,
	String baseClassPath
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />The document where the classes are searched</dd><dt>classPath</dt><dd>Type: System.String<br />The class path of the tested class.</dd><dt>baseClassPath</dt><dd>Type: System.String<br />The base class path.</dd></dl>

#### Return Value
Type: Nullable(Boolean)<br />`true` if the class is derived, `false` if it is not. If no value is returned, some references could not be resolved to get the answer.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalReferenceDocumentExtensions">ExternalReferenceDocumentExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom">ClassIsDerivedFrom Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />