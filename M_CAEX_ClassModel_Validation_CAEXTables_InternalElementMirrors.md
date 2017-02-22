# CAEXTables.InternalElementMirrors Method 
 

Gets the InternalElement-Mirror Objects for a specified InternalElement. The Method will block, if any update tasks are pending.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<InternalElementType> InternalElementMirrors(
	InternalElementType master
)
```

**VB**<br />
``` VB
Public Function InternalElementMirrors ( 
	master As InternalElementType
) As IEnumerable(Of InternalElementType)
```

**C++**<br />
``` C++
public:
IEnumerable<InternalElementType^>^ InternalElementMirrors(
	InternalElementType^ master
)
```

**J#**<br />
``` J#
public IEnumerable<InternalElementType> InternalElementMirrors(
	InternalElementType master
)
```


#### Parameters
&nbsp;<dl><dt>master</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The master InternalElement</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>)<br />IEnumerable<InternalElementType> of all mirrors of the specified master-InternalElement.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />