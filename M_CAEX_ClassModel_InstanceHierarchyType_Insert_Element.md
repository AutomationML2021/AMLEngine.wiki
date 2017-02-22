# InstanceHierarchyType.Insert_Element Method 
 

Appending a class instance object to this hierarchy. Only instance objects of <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a> are inserted. This is an alternative call for <a href="M_CAEX_ClassModel_InstanceHierarchyType_Insert_NewInstance">Insert_NewInstance(TypeBase)</a>.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool Insert_Element(
	TypeBase elementToInsert
)
```

**VB**<br />
``` VB
Public Function Insert_Element ( 
	elementToInsert As TypeBase
) As Boolean
```

**C++**<br />
``` C++
public:
bool Insert_Element(
	TypeBase^ elementToInsert
)
```

**J#**<br />
``` J#
public boolean Insert_Element(
	TypeBase elementToInsert
)
```


#### Parameters
&nbsp;<dl><dt>elementToInsert</dt><dd>Type: TypeBase<br />The element to insert.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if successfully inserted, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InstanceHierarchyType">InstanceHierarchyType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />