# RoleFamilyType.GetDerivedInterfaces Method 
 

Gets the derived interfaces, which include the interfaces of this element

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public override List<InterfaceClassType> GetDerivedInterfaces(
	bool includeOwn = true
)
```

**C++**<br />
``` C++
public:
virtual List<InterfaceClassType^>^ GetDerivedInterfaces(
	bool includeOwn = true
) override
```


#### Parameters
&nbsp;<dl><dt>includeOwn (Optional)</dt><dd>Type: System.Boolean<br /></dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>)<br />List<InterfaceClassType>.

#### Implements
<a href="M_CAEX_ClassModel_IObjectWithExternalInterface_GetDerivedInterfaces">IObjectWithExternalInterface.GetDerivedInterfaces(Boolean)</a><br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />