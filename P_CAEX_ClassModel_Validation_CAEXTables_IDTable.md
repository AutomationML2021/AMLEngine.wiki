# CAEXTables.IDTable Property 
 

The ID-Table. This Table contains all registered CAEX-Elements with IDs, that are InternalElements an InterfaceClasses. The Table can be updated with the <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a> for all Elements in the current document or with one of the single Element update methods.
&nbsp;<ul><li><a href="M_CAEX_ClassModel_Validation_CAEXTables_AddCAEXObject">AddCAEXObject(CAEXBasicObject, Boolean)</a></li><li><a href="M_CAEX_ClassModel_Validation_CAEXTables_RemoveCAEXObject">RemoveCAEXObject(CAEXBasicObject, Boolean)</a></li><li><a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateCAEXObjectRegistration">UpdateCAEXObjectRegistration(CAEXBasicObject, Boolean, Boolean)</a></li></ul>&nbsp;
Access to the Property will block, if any update tasks are pending.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXTable<XmlElement> IDTable { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IDTable As CAEXTable(Of XmlElement)
	Get
```

**C++**<br />
``` C++
public:
property CAEXTable<XmlElement^>^ IDTable {
	CAEXTable<XmlElement^>^ get ();
}
```

**J#**<br />
``` J#
/** @property */
public CAEXTable<XmlElement> get_IDTable()

```


#### Property Value
Type: <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable</a>(XmlElement)<br />The Table with CAEX-Elements, using the ID-Attribute as a Key.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />