# AttributeType.GetDerivedAttributes Method 
 

An attribute type does not have any class references and therefore no derived attributes. If includeOwn is set to false, the returned list will always be the empty list.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public List<AttributeType> GetDerivedAttributes(
	bool includeOwn = false
)
```

**VB**<br />
``` VB
Public Function GetDerivedAttributes ( 
	Optional includeOwn As Boolean = false
) As List(Of AttributeType)
```

**C++**<br />
``` C++
public:
virtual List<AttributeType^>^ GetDerivedAttributes(
	bool includeOwn = false
) sealed
```

**J#**<br />
``` J#
public final List<AttributeType> GetDerivedAttributes(
	boolean includeOwn = false
)
```


#### Parameters
&nbsp;<dl><dt>includeOwn (Optional)</dt><dd>Type: System.Boolean<br />If set to true, the own attributes are added to the collection.</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />a list of CAEX attributes

#### Implements
<a href="M_CAEX_ClassModel_IObjectWithAttributes_GetDerivedAttributes">IObjectWithAttributes.GetDerivedAttributes(Boolean)</a><br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />