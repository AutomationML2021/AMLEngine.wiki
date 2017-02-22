# SystemUnitClassType.Insert_InternalElement Method 
 

Adding an InternalElement to this object. Remark: When inserting the same object at different positions, it is only inserted at the last desired position. If you want to insert the same element more than once, you have to create a clone copy of the object.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void Insert_InternalElement(
	InternalElementType internalElement,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Sub Insert_InternalElement ( 
	internalElement As InternalElementType,
	Optional asFirst As Boolean = true
)
```

**C++**<br />
``` C++
public:
void Insert_InternalElement(
	InternalElementType^ internalElement, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public void Insert_InternalElement(
	InternalElementType internalElement,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElement to insert.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />Insert as first if set to true (default), otherwise append as last</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />