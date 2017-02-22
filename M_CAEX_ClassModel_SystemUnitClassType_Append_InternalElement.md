# SystemUnitClassType.Append_InternalElement Method 
 

Inserts the internal element after the defined Predecessor. If the Predecessor is null, the InternalElement is inserted at the first position of any other InternalElements

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void Append_InternalElement(
	InternalElementType internalElement,
	InternalElementType internalElementPredecessor
)
```

**VB**<br />
``` VB
Public Sub Append_InternalElement ( 
	internalElement As InternalElementType,
	internalElementPredecessor As InternalElementType
)
```

**C++**<br />
``` C++
public:
void Append_InternalElement(
	InternalElementType^ internalElement, 
	InternalElementType^ internalElementPredecessor
)
```

**J#**<br />
``` J#
public void Append_InternalElement(
	InternalElementType internalElement,
	InternalElementType internalElementPredecessor
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The internal element.</dd><dt>internalElementPredecessor</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The internal element predecessor.</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />