# CAEXPathBuilder.InternalLinkReferencePath Method 
 

Builds the reference Path for an Interface-Reference in an InternalLink

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string InternalLinkReferencePath(
	SystemUnitClassType systemUnitClass,
	InterfaceClassType interfaceClass
)
```

**VB**<br />
``` VB
Public Shared Function InternalLinkReferencePath ( 
	systemUnitClass As SystemUnitClassType,
	interfaceClass As InterfaceClassType
) As String
```

**C++**<br />
``` C++
public:
static String^ InternalLinkReferencePath(
	SystemUnitClassType^ systemUnitClass, 
	InterfaceClassType^ interfaceClass
)
```

**J#**<br />
``` J#
public static String InternalLinkReferencePath(
	SystemUnitClassType systemUnitClass,
	InterfaceClassType interfaceClass
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The system unit class.</dd><dt>interfaceClass</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The interface class.</dd></dl>

#### Return Value
Type: String<br />System.String.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />