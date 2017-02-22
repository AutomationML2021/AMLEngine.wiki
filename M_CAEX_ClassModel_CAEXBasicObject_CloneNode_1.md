# CAEXBasicObject.CloneNode Method (Boolean, Boolean)
 

Clones the node.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public TypeBase CloneNode(
	bool deepClone,
	bool assignNewGuidsToIEs
)
```

**VB**<br />
``` VB
Public Function CloneNode ( 
	deepClone As Boolean,
	assignNewGuidsToIEs As Boolean
) As TypeBase
```

**C++**<br />
``` C++
public:
TypeBase^ CloneNode(
	bool deepClone, 
	bool assignNewGuidsToIEs
)
```

**J#**<br />
``` J#
public TypeBase CloneNode(
	boolean deepClone,
	boolean assignNewGuidsToIEs
)
```


#### Parameters
&nbsp;<dl><dt>deepClone</dt><dd>Type: System.Boolean<br />if set to `true` [deep clone].</dd><dt>assignNewGuidsToIEs</dt><dd>Type: System.Boolean<br />if set to `true` [assign new guids to i es].</dd></dl>

#### Return Value
Type: TypeBase<br />TypeBase.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_CloneNode">CloneNode Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />