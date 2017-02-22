# ExternalReferenceType.LoadOrGetReferencedDocument Method 
 

Loads the external reference in a new CAEXDocument, which will be added to the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> of the current CAEXDocument. The new CAEXDocument is a separate document and no libraries are merged to the current document. This Method doesn't change any references, which use the alias of this external reference. Use the Merge Reference Method <a href="M_CAEX_ClassModel_ExternalReferenceType_ResolveReference">ResolveReference()</a> to achieve this. If this instance doesn't have an alias, the document is not loaded. If a referenced document for this alias already exists, the existing document is returned.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXDocument LoadOrGetReferencedDocument()
```

**VB**<br />
``` VB
Public Function LoadOrGetReferencedDocument As CAEXDocument
```

**C++**<br />
``` C++
public:
CAEXDocument^ LoadOrGetReferencedDocument()
```

**J#**<br />
``` J#
public CAEXDocument LoadOrGetReferencedDocument()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_ExternalReferenceType">ExternalReferenceType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />