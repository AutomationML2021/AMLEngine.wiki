# CAEXDocument.ReferencedDocuments Property 
 

Gets the referenced documents of this instance. Referenced Documents are all documents, which are referenced in an ExternalReference and loaded from externalReferences. The referenced documents can be loaded with <a href="M_CAEX_ClassModel_ExternalReferenceType_LoadOrGetReferencedDocument">LoadOrGetReferencedDocument()</a>.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public Dictionary<string, CAEXDocument> ReferencedDocuments { get; }
```

**C++**<br />
``` C++
public:
property Dictionary<String^, CAEXDocument^>^ ReferencedDocuments {
	Dictionary<String^, CAEXDocument^>^ get ();
}
```


#### Property Value
Type: Dictionary(String, <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>)<br />The referenced documents.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />