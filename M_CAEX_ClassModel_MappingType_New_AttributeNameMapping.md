# MappingType.New_AttributeNameMapping Method 
 

Adding a new AttributeNameMapping to this MappingObject. An AttributeNameMapping allows the definition of the mapping between attribute names of corresponding RoleClasses and SystemUnitClasses.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public AttributeNameMappingType New_AttributeNameMapping(
	string systemUnitAttributeName,
	string roleAttributeName
)
```

**VB**<br />
``` VB
Public Function New_AttributeNameMapping ( 
	systemUnitAttributeName As String,
	roleAttributeName As String
) As AttributeNameMappingType
```

**C++**<br />
``` C++
public:
AttributeNameMappingType^ New_AttributeNameMapping(
	String^ systemUnitAttributeName, 
	String^ roleAttributeName
)
```

**J#**<br />
``` J#
public AttributeNameMappingType New_AttributeNameMapping(
	String systemUnitAttributeName,
	String roleAttributeName
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitAttributeName</dt><dd>Type: System.String<br />The attribute name of the SystemUnitClass</dd><dt>roleAttributeName</dt><dd>Type: System.String<br />The attribute name of the RoleClass</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeNameMappingType">AttributeNameMappingType</a><br />The new AttributeNameMapping element

## See Also


#### Reference
<a href="T_CAEX_ClassModel_MappingType">MappingType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />