# RoleFamilyType.Insert_Element Method 
 

Inserting an element generically to this object. If nothing else is explicit defined, the element is inserted as the first element of it's Type.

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
&nbsp;<dl><dt>elementToInsert</dt><dd>Type: TypeBase<br />The element to insert.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if `true`, the element is inserted as the first of it's type, otherwise as the last</dd></dl>

#### Return Value
Type: Boolean<br />`true` if XXXX, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />