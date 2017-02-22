# CAEXTables.UpdateAllTables Method 
 

Update all Tables which makes access to CAEXElements with keys faster. All Descendants of the CAEXFile-Node, which are managed, are registered with their actual Keys. If a Key changes for a Caex-Object, <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateCAEXObjectRegistration">UpdateCAEXObjectRegistration(CAEXBasicObject, Boolean, Boolean)</a> should be called. This Method is queued in the update execution queue if the async-Parameter is true. If the Task is completed, a <a href="E_CAEX_ClassModel_Validation_CAEXTables_TableUpdateEvent">TableUpdateEvent</a> is raised with UpdateAction set to <a href="T_CAEX_ClassModel_Validation_UpdateActionEnum">UpdateTaskCompleted</a>. 

## Remarks
For an asynchronous execution, this Method will only be executed, if it is not already waiting in the Update Execution Queue or already processing. If it is already running or waiting, the Call is not queued and the method returns false. If a synchronous execution is specified, all pending updates are aborted and the Tables are updated immediately.

#### Return Value
Type: Boolean<br />`true`, if this method call is queued in the update execution queue

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool UpdateAllTables(
	bool async = true
)
```

**VB**<br />
``` VB
Public Function UpdateAllTables ( 
	Optional async As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
bool UpdateAllTables(
	bool async = true
)
```

**J#**<br />
``` J#
public boolean UpdateAllTables(
	boolean async = true
)
```


#### Parameters
&nbsp;<dl><dt>async (Optional)</dt><dd>Type: System.Boolean<br />if set to `true`, the method is queued and runs asynchronously, otherwise synchronously</dd></dl>

#### Return Value
Type: Boolean

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />