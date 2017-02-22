# CAEXDocument.Repair Method 
 

Repairs the specified validated element. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool Repair(
	ValidationElement validatedElement,
	RepairTypeEnum selectedRepairOption
)
```

**VB**<br />
``` VB
Public Function Repair ( 
	validatedElement As ValidationElement,
	selectedRepairOption As RepairTypeEnum
) As Boolean
```

**C++**<br />
``` C++
public:
bool Repair(
	ValidationElement^ validatedElement, 
	RepairTypeEnum selectedRepairOption
)
```

**J#**<br />
``` J#
public boolean Repair(
	ValidationElement validatedElement,
	RepairTypeEnum selectedRepairOption
)
```


#### Parameters
&nbsp;<dl><dt>validatedElement</dt><dd>Type: <a href="T_CAEX_ClassModel_Validation_ValidationElement">CAEX_ClassModel.Validation.ValidationElement</a><br />The validated element.</dd><dt>selectedRepairOption</dt><dd>Type: <a href="T_CAEX_ClassModel_Validation_RepairTypeEnum">CAEX_ClassModel.Validation.RepairTypeEnum</a><br />The selected repair option.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if Element has been repaired, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br /><a href="M_CAEX_ClassModel_CAEXDocument_ValidateAll">CAEXDocument.ValidateAll()</a><br />