# CAEXBasicObject.Insert_TypeBaseElement Method 
 

Generic method to insert an element of type TypeBase in this object. This method could be declared as abstract, but then all inherited classes have to implement this method but not all inherited classes use this method.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool Insert_TypeBaseElement(
	TypeBase elementToInsert,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function Insert_TypeBaseElement ( 
	elementToInsert As TypeBase,
	Optional asFirst As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
bool Insert_TypeBaseElement(
	TypeBase^ elementToInsert, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public boolean Insert_TypeBaseElement(
	TypeBase elementToInsert,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>elementToInsert</dt><dd>Type: TypeBase<br />an object to be inserted</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if `true`, the element is inserted as the first of it's type, otherwise as the last.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if successfully inserted, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />