# CAEXFileType.Import_ExternalReference Method 
 

Importing an ExternalReference from another document context. If another externalReference with the same path and the same alias Attribute exists, nothing is imported.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public ExternalReferenceType Import_ExternalReference(
	ExternalReferenceType externalReference
)
```

**VB**<br />
``` VB
Public Function Import_ExternalReference ( 
	externalReference As ExternalReferenceType
) As ExternalReferenceType
```

**C++**<br />
``` C++
public:
ExternalReferenceType^ Import_ExternalReference(
	ExternalReferenceType^ externalReference
)
```

**J#**<br />
``` J#
public ExternalReferenceType Import_ExternalReference(
	ExternalReferenceType externalReference
)
```


#### Parameters
&nbsp;<dl><dt>externalReference</dt><dd>Type: <a href="T_CAEX_ClassModel_ExternalReferenceType">CAEX_ClassModel.ExternalReferenceType</a><br />The externalReference to import to this document</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_ExternalReferenceType">ExternalReferenceType</a><br />New ExternalReferenceType, inserted in the CAEXFile.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />