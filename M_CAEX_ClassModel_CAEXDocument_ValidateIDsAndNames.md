# CAEXDocument.ValidateIDsAndNames Method 
 

Gets all MetaData-Validation Occurrences, all ID-Validation Occurrences and all Path-Validation Occurrences. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<ValidationElement> ValidateIDsAndNames()
```

**VB**<br />
``` VB
Public Function ValidateIDsAndNames As IEnumerable(Of ValidationElement)
```

**C++**<br />
``` C++
public:
IEnumerable<ValidationElement^>^ ValidateIDsAndNames()
```

**J#**<br />
``` J#
public IEnumerable<ValidationElement> ValidateIDsAndNames()
```


#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement</a>)<br />IEnumerable<ValidationElement>.

## Remarks
This Method should be used instead of the <a href="M_CAEX_ClassModel_CAEXFileType_UpdateCAEXObjectHashListsWithValidation">UpdateCAEXObjectHashListsWithValidation(Dictionary(String, CAEXBasicObject), Boolean)</a> if only ID- and Name related issues should be detected in the CAEX-Document.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br /><a href="M_CAEX_ClassModel_CAEXDocument_ValidateAll">CAEXDocument.ValidateAll()</a><br />