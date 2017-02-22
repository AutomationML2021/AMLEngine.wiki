# CAEXTables.InternalLinkPartners Method 
 

returns a collection of registered InternalLink-Partners for the specified external interface.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXBasicObject> InternalLinkPartners(
	InterfaceClassType externalInterface
)
```

**VB**<br />
``` VB
Public Function InternalLinkPartners ( 
	externalInterface As InterfaceClassType
) As IEnumerable(Of CAEXBasicObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXBasicObject^>^ InternalLinkPartners(
	InterfaceClassType^ externalInterface
)
```

**J#**<br />
``` J#
public IEnumerable<CAEXBasicObject> InternalLinkPartners(
	InterfaceClassType externalInterface
)
```


#### Parameters
&nbsp;<dl><dt>externalInterface</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The external interface.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />IEnumerable<CAEXBasicObject>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />