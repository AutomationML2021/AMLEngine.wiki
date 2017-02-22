# CAEXTables.ManagedByApplication Property 
 

Gets or sets a value indicating whether the Tables are managed by an Engine application. 

## Examples
This sample shows how to enabled the AmlEngine to use the DocumentTables for fast Access. 
```
{
 CAEXDocument document = CAEXDocument.LoadFromFile ("myDoc.aml")
 document.Tables.UpdateAllTables();
 document.Tables.ManagedByApplication = true;
}
```


**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool ManagedByApplication { get; set; }
```

**VB**<br />
``` VB
Public Property ManagedByApplication As Boolean
	Get
	Set
```

**C++**<br />
``` C++
public:
property bool ManagedByApplication {
	bool get ();
	void set (bool value);
}
```

**J#**<br />
``` J#
/** @property */
public boolean get_ManagedByApplication()
/** @property */
public void set_ManagedByApplication(boolean value)

```


#### Property Value
Type: Boolean<br />`true` if [managed by application]; otherwise, `false`.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />