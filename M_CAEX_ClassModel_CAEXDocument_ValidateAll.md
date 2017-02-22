# CAEXDocument.ValidateAll Method 
 

Get Validation Information for all elements, which have validation issues. The <a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement</a> provides detailed information about available Repair Options and an additional Information Text. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<ValidationElement> ValidateAll()
```

**VB**<br />
``` VB
Public Function ValidateAll As IEnumerable(Of ValidationElement)
```

**C++**<br />
``` C++
public:
IEnumerable<ValidationElement^>^ ValidateAll()
```

**J#**<br />
``` J#
public IEnumerable<ValidationElement> ValidateAll()
```


#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement</a>)<br />Validation Information for CAEXObjects. An Element may have more than one ValidationElement associated to it.

## Examples
This sample shows how to validate a document and invoke the repair of all Elements found with a Double ID 
```
{
 CAEXDocument document = CAEXDocument.LoadFromFile ("myDoc.aml")
 document.Tables.UpdateAllTables();
 foreach ( var isValidated in document.ValidateAll())
 {
    if (isValidated.AvailableRepairOptions.HasFlag (RepairTypeEnum.GenerateUniqueIDForDoubles))
    {
        document.Repair (isValidated, RepairTypeEnum.GenerateUniqueIDForDoubles);
    }
 }
}
```


## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />