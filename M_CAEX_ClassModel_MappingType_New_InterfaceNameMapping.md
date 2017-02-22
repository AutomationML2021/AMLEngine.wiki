# MappingType.New_InterfaceNameMapping Method 
 

Mapping of interface names of corresponding RoleClasses and SystemUnitClasses.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InterfaceNameMappingType New_InterfaceNameMapping(
	string systemUnitInterfaceName,
	string roleInterfaceName
)
```

**VB**<br />
``` VB
Public Function New_InterfaceNameMapping ( 
	systemUnitInterfaceName As String,
	roleInterfaceName As String
) As InterfaceNameMappingType
```

**C++**<br />
``` C++
public:
InterfaceNameMappingType^ New_InterfaceNameMapping(
	String^ systemUnitInterfaceName, 
	String^ roleInterfaceName
)
```

**J#**<br />
``` J#
public InterfaceNameMappingType New_InterfaceNameMapping(
	String systemUnitInterfaceName,
	String roleInterfaceName
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitInterfaceName</dt><dd>Type: System.String<br />The name of the interface in the SystemUnitClass</dd><dt>roleInterfaceName</dt><dd>Type: System.String<br />The name of the interface in the RoleClass</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InterfaceNameMappingType">InterfaceNameMappingType</a><br />The new InterfaceNameMapping element

## See Also


#### Reference
<a href="T_CAEX_ClassModel_MappingType">MappingType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />