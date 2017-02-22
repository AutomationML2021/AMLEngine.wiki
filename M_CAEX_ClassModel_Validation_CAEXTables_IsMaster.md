# CAEXTables.IsMaster Method 
 

Determines whether the specified InternalElement is master. The Method will block, if any update tasks are pending.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool IsMaster(
	InternalElementType element
)
```

**VB**<br />
``` VB
Public Function IsMaster ( 
	element As InternalElementType
) As Boolean
```

**C++**<br />
``` C++
public:
bool IsMaster(
	InternalElementType^ element
)
```

**J#**<br />
``` J#
public boolean IsMaster(
	InternalElementType element
)
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The element.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if the specified element is master; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />