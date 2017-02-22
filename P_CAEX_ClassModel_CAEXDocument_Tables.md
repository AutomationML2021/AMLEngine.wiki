# CAEXDocument.Tables Property 
 

Gets the Tables for fast access to CAEX-Elements. These Tables are also used for the Document Validation. To validate a Document, all Tables have to be updated, if they are not permanently managed, with a call to <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a>. For permanent Administration the methods <a href="M_CAEX_ClassModel_Validation_CAEXTables_AddCAEXObject">AddCAEXObject(CAEXBasicObject, Boolean)</a> and <a href="M_CAEX_ClassModel_Validation_CAEXTables_RemoveCAEXObject">RemoveCAEXObject(CAEXBasicObject, Boolean)</a> can be used.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXTables Tables { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Tables As CAEXTables
	Get
```

**C++**<br />
``` C++
public:
property CAEXTables^ Tables {
	CAEXTables^ get ();
}
```

**J#**<br />
``` J#
/** @property */
public CAEXTables get_Tables()

```


#### Property Value
Type: <a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables</a><br />The tables.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />