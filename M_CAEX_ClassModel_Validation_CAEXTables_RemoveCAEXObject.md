# CAEXTables.RemoveCAEXObject Method 
 

Removes the specified Caex-Object from all Tables. If the asynchronous mode is selected, this Method is queued in the update execution queue. If the Task is completed, an <a href="E_CAEX_ClassModel_Validation_CAEXTables_TableUpdateEvent">TableUpdateEvent</a> is raised with UpdateAction. set to <a href="T_CAEX_ClassModel_Validation_UpdateActionEnum">UpdateTaskCompleted</a>.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool RemoveCAEXObject(
	CAEXBasicObject caexObject,
	bool async = true
)
```

**VB**<br />
``` VB
Public Function RemoveCAEXObject ( 
	caexObject As CAEXBasicObject,
	Optional async As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
bool RemoveCAEXObject(
	CAEXBasicObject^ caexObject, 
	bool async = true
)
```

**J#**<br />
``` J#
public boolean RemoveCAEXObject(
	CAEXBasicObject caexObject,
	boolean async = true
)
```


#### Parameters
&nbsp;<dl><dt>caexObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The caex object.</dd><dt>async (Optional)</dt><dd>Type: System.Boolean<br />if set to `true`, the method is queued and runs asynchronously, otherwise synchronously.</dd></dl>

#### Return Value
Type: Boolean

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />