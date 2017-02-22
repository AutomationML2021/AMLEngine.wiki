# CAEXTables.UpdateAllReferenceAttributes Method 
 

Updates all Path- and ID-References to the specified CaexElement. This Method changes the value of the Reference-Attribute in all CAEX-Objects which are registered in the <a href="P_CAEX_ClassModel_Validation_CAEXTables_PathRefTable">PathRefTable</a> and <a href="P_CAEX_ClassModel_Validation_CAEXTables_IDRefTable">IDRefTable</a>. For each updated reference a <a href="E_CAEX_ClassModel_Validation_CAEXTables_TableUpdateEvent">TableUpdateEvent</a> is raised with UpdateAction set to <a href="T_CAEX_ClassModel_Validation_UpdateActionEnum">IDReferenceChanged</a> for changed ID-Reference and <a href="T_CAEX_ClassModel_Validation_UpdateActionEnum">PathReferenceChanged</a> for changed Path-References. If the asynchronous mode is selected, this Method is queued in the update execution queue. If the Task is completed, a <a href="E_CAEX_ClassModel_Validation_CAEXTables_TableUpdateEvent">TableUpdateEvent</a> is raised with UpdateAction set to <a href="T_CAEX_ClassModel_Validation_UpdateActionEnum">UpdateTaskCompleted</a>.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool UpdateAllReferenceAttributes(
	CAEXBasicObject CaexElement,
	bool deep = false,
	bool async = true
)
```

**VB**<br />
``` VB
Public Function UpdateAllReferenceAttributes ( 
	CaexElement As CAEXBasicObject,
	Optional deep As Boolean = false,
	Optional async As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
bool UpdateAllReferenceAttributes(
	CAEXBasicObject^ CaexElement, 
	bool deep = false, 
	bool async = true
)
```

**J#**<br />
``` J#
public boolean UpdateAllReferenceAttributes(
	CAEXBasicObject CaexElement,
	boolean deep = false,
	boolean async = true
)
```


#### Parameters
&nbsp;<dl><dt>CaexElement</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The caex element whose CAEX-Path is analyzed and may cause an attribute-Update in a referencing Element.</dd><dt>deep (Optional)</dt><dd>Type: System.Boolean<br />if set to `true`, the node and all its descendants are updated. Default value is `false`</dd><dt>async (Optional)</dt><dd>Type: System.Boolean<br />if set to `true`, the method is queued and runs asynchronously, otherwise synchronously</dd></dl>

#### Return Value
Type: Boolean

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## Examples
As an example, the update of references should be done, if the Name of a RoleClass changes. At first, the Registration of the RoleClass and all it's subordinate RoleClasses has to change. After the Registration has been updated, the References to the RoleClass and its subordinate RoleClasses should be updated. In each Update-Call the Deep-Option is set. 
```
{
   // use the deep Option, because the Path of a Subordinate Class depends of the Name
   // of all its parents.
   bool deep=true;

   roleClass.Name.Value = "newName";
   UpdateCAEXObjectRegistration(roleClass, deep);
   UpdateAllReferenceAttributes(roleClass, deep);
}
```


## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />