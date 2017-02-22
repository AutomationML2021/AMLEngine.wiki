# InterfaceClassType.GetDerivedAttributes Method 
 

Only InterfaceFamilyType objects do have class references and may contain derived attributes (InterfaceFamilyType is derived from this class). For ExternalInterfaces the own attributes are returned, if includeOwn ist true [default].

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public virtual List<AttributeType> GetDerivedAttributes(
	bool includeOwn = true
)
```

**VB**<br />
``` VB
Public Overridable Function GetDerivedAttributes ( 
	Optional includeOwn As Boolean = true
) As List(Of AttributeType)
```

**C++**<br />
``` C++
public:
virtual List<AttributeType^>^ GetDerivedAttributes(
	bool includeOwn = true
)
```

**J#**<br />
``` J#
public List<AttributeType> GetDerivedAttributes(
	boolean includeOwn = true
)
```


#### Parameters
&nbsp;<dl><dt>includeOwn (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="includeOwn"/> documentation for "M:CAEX_ClassModel.InterfaceClassType.GetDerivedAttributes(System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />List<AttributeType>.

#### Implements
<a href="M_CAEX_ClassModel_IObjectWithAttributes_GetDerivedAttributes">IObjectWithAttributes.GetDerivedAttributes(Boolean)</a><br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />