# CAEXDocument.ValidateReferences Method 
 

Validates all references to CAEX-Objects via an ID-Attribute or a CAEX-Path. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<ValidationElement> ValidateReferences()
```

**VB**<br />
``` VB
Public Function ValidateReferences As IEnumerable(Of ValidationElement)
```

**C++**<br />
``` C++
public:
IEnumerable<ValidationElement^>^ ValidateReferences()
```

**J#**<br />
``` J#
public IEnumerable<ValidationElement> ValidateReferences()
```


#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement</a>)<br />an IEnumerable<ValidationElement> of all detected Reference related validation issues.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br /><a href="M_CAEX_ClassModel_CAEXDocument_ValidateAll">CAEXDocument.ValidateAll()</a><br />