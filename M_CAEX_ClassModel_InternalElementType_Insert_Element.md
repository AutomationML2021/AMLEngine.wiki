# InternalElementType.Insert_Element Method 
 

Inserting an element of base type TypeBase to this object. The Element is inserted at the first Element of any existing Elements of the same Type if nothing else is explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool Insert_Element(
	TypeBase elementToInsert,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function Insert_Element ( 
	elementToInsert As TypeBase,
	Optional asFirst As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
bool Insert_Element(
	TypeBase^ elementToInsert, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public boolean Insert_Element(
	TypeBase elementToInsert,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>elementToInsert</dt><dd>Type: TypeBase<br />The element to insert.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />Inserted at first element (true) or appended as last (false),</dd></dl>

#### Return Value
Type: Boolean<br />`true` if inserted, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />