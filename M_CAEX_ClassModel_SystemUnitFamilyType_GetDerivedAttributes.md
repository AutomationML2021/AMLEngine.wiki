# SystemUnitFamilyType.GetDerivedAttributes Method 
 

Obtain a list of attributes that are derived from base classes. The List will also contain the elements own attributes.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public override List<AttributeType> GetDerivedAttributes(
	bool includeOwn = true
)
```

**VB**<br />
``` VB
Public Overrides Function GetDerivedAttributes ( 
	Optional includeOwn As Boolean = true
) As List(Of AttributeType)
```

**C++**<br />
``` C++
public:
virtual List<AttributeType^>^ GetDerivedAttributes(
	bool includeOwn = true
) override
```

**J#**<br />
``` J#
public List<AttributeType> GetDerivedAttributes(
	boolean includeOwn = true
)
```


#### Parameters
&nbsp;<dl><dt>includeOwn (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="includeOwn"/> documentation for "M:CAEX_ClassModel.SystemUnitFamilyType.GetDerivedAttributes(System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />List<AttributeType>.

#### Implements
<a href="M_CAEX_ClassModel_IObjectWithAttributes_GetDerivedAttributes">IObjectWithAttributes.GetDerivedAttributes(Boolean)</a><br /><a href="M_CAEX_ClassModel_IObjectWithAttributes_GetDerivedAttributes">IObjectWithAttributes.GetDerivedAttributes(Boolean)</a><br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitFamilyType">SystemUnitFamilyType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />