# CAEXFileType.AddObjToHashList Method 
 

**Note: This API is now obsolete.**

This method adds a CAEX object to the hash list. If required, it performs validation steps and can auto repair some errors.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute]
public void AddObjToHashList(
	bool withValidation,
	CAEXObject obj,
	Dictionary<string, CAEXBasicObject> iDAndNameErrorList,
	bool autoRepair
)
```

**VB**<br />
``` VB
<ObsoleteAttribute>
Public Sub AddObjToHashList ( 
	withValidation As Boolean,
	obj As CAEXObject,
	iDAndNameErrorList As Dictionary(Of String, CAEXBasicObject),
	autoRepair As Boolean
)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute]
void AddObjToHashList(
	bool withValidation, 
	CAEXObject^ obj, 
	Dictionary<String^, CAEXBasicObject^>^ iDAndNameErrorList, 
	bool autoRepair
)
```

**J#**<br />
``` J#
/** @attribute ObsoleteAttribute */
public void AddObjToHashList(
	boolean withValidation,
	CAEXObject obj,
	Dictionary<String, CAEXBasicObject> iDAndNameErrorList,
	boolean autoRepair
)
```


#### Parameters
&nbsp;<dl><dt>withValidation</dt><dd>Type: System.Boolean<br />True if this method should perform validations. This is a little bit slower than without validation.</dd><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the CAEX object</dd><dt>iDAndNameErrorList</dt><dd>Type: System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />The i d and name error list.</dd><dt>autoRepair</dt><dd>Type: System.Boolean<br />true if this method shall automatically repair ID and name related issues wherever possible.</dd></dl>

## Remarks
With Version 3.0 of the AMLEngine the Management of the ObjectTables are separated from Validation. To add an object to the Tables use <a href="M_CAEX_ClassModel_Validation_CAEXTables_AddCAEXObject">AddCAEXObject(CAEXBasicObject, Boolean)</a>. Validation and Repair can be performed with <a href="M_CAEX_ClassModel_CAEXDocument_ValidateIDsAndNames">ValidateIDsAndNames()</a> and <a href="M_CAEX_ClassModel_CAEXDocument_Repair">Repair(ValidationElement, RepairTypeEnum)</a>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />