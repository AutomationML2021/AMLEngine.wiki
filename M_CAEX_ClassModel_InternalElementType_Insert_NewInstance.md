# InternalElementType.Insert_NewInstance Method 
 

Inserting a new class instance to this object at the First Position of any other Element with the same Type if nothing else is explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public override bool Insert_NewInstance(
	TypeBase newInstanceObject,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Overrides Function Insert_NewInstance ( 
	newInstanceObject As TypeBase,
	Optional asFirst As Boolean = true
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Insert_NewInstance(
	TypeBase^ newInstanceObject, 
	bool asFirst = true
) override
```

**J#**<br />
``` J#
public boolean Insert_NewInstance(
	TypeBase newInstanceObject,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>newInstanceObject</dt><dd>Type: TypeBase<br />The instance of a class to be inserted at this object. The instance can be of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>, <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a> or <a href="T_CAEX_ClassModel_RoleRequirementsType">RoleRequirementsType</a></dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if true, inserted as first, otherwise appended as last</dd></dl>

#### Return Value
Type: Boolean<br />`true` if inserted, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />