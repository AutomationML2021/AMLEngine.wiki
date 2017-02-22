# InternalElementType.GetDerivedInterfaces Method 
 

Obtain a list of interfaces that are derived from base classes. The List will also contain the elements own attributes.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public override List<InterfaceClassType> GetDerivedInterfaces(
	bool includeOwn = true
)
```

**VB**<br />
``` VB
Public Overrides Function GetDerivedInterfaces ( 
	Optional includeOwn As Boolean = true
) As List(Of InterfaceClassType)
```

**C++**<br />
``` C++
public:
virtual List<InterfaceClassType^>^ GetDerivedInterfaces(
	bool includeOwn = true
) override
```

**J#**<br />
``` J#
public List<InterfaceClassType> GetDerivedInterfaces(
	boolean includeOwn = true
)
```


#### Parameters
&nbsp;<dl><dt>includeOwn (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="includeOwn"/> documentation for "M:CAEX_ClassModel.InternalElementType.GetDerivedInterfaces(System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>)<br />List<AttributeType>.

#### Implements
<a href="M_CAEX_ClassModel_IObjectWithExternalInterface_GetDerivedInterfaces">IObjectWithExternalInterface.GetDerivedInterfaces(Boolean)</a><br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />