# CAEXTables.UpdateExternalReferenceAttributes Method 
 

Updates the external reference attributes.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool UpdateExternalReferenceAttributes(
	CAEXBasicObject caexObject,
	bool async = true
)
```

**VB**<br />
``` VB
Public Function UpdateExternalReferenceAttributes ( 
	caexObject As CAEXBasicObject,
	Optional async As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
bool UpdateExternalReferenceAttributes(
	CAEXBasicObject^ caexObject, 
	bool async = true
)
```

**J#**<br />
``` J#
public boolean UpdateExternalReferenceAttributes(
	CAEXBasicObject caexObject,
	boolean async = true
)
```


#### Parameters
&nbsp;<dl><dt>caexObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The caex object.</dd><dt>async (Optional)</dt><dd>Type: System.Boolean<br />if set to `true` [asynchronous].</dd></dl>

#### Return Value
Type: Boolean<br />`true` if XXXX, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />