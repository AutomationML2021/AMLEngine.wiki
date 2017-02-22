# SystemUnitClassType.Insert_NewInstance Method 
 

Inserting a new class instance to this object. This method can be overridden in derived classes. The Instance is inserted as the first instance of any other element with the same type if nothing else is explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public virtual bool Insert_NewInstance(
	TypeBase newInstanceObject,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Overridable Function Insert_NewInstance ( 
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
)
```

**J#**<br />
``` J#
public boolean Insert_NewInstance(
	TypeBase newInstanceObject,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>newInstanceObject</dt><dd>Type: TypeBase<br />The instance of a class to be inserted at this object. The instance can be of type if `true`, inserted as first (default), otherwise at last<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>, <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a></dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="asFirst"/> documentation for "M:CAEX_ClassModel.SystemUnitClassType.Insert_NewInstance(Altova.Xml.TypeBase,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />True if insertion was successful, else false.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />