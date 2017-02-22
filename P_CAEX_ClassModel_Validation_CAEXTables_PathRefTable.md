# CAEXTables.PathRefTable Property 
 

Gets the Path-Reference-Table. This Table contains all CAEX-Objects, which have a reference to another CAEX-Element via the CAEX-Path. The Table can be updated with the <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a> for all Elements in the current document or with one of the single Element update methods.
&nbsp;<ul><li><a href="M_CAEX_ClassModel_Validation_CAEXTables_AddCAEXObject">AddCAEXObject(CAEXBasicObject, Boolean)</a></li><li><a href="M_CAEX_ClassModel_Validation_CAEXTables_RemoveCAEXObject">RemoveCAEXObject(CAEXBasicObject, Boolean)</a></li><li><a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateCAEXObjectRegistration">UpdateCAEXObjectRegistration(CAEXBasicObject, Boolean, Boolean)</a></li></ul>&nbsp;
Access to the Property will block, if any update tasks are pending.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXTable<ReferenceElement> PathRefTable { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property PathRefTable As CAEXTable(Of ReferenceElement)
	Get
```

**C++**<br />
``` C++
public:
property CAEXTable<ReferenceElement^>^ PathRefTable {
	CAEXTable<ReferenceElement^>^ get ();
}
```

**J#**<br />
``` J#
/** @property */
public CAEXTable<ReferenceElement> get_PathRefTable()

```


#### Property Value
Type: <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable</a>(<a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>)<br />The Table with CAEX-Elements, referencing others using the CAEX-Path.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />