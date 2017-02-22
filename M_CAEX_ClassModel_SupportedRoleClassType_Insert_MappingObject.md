# SupportedRoleClassType.Insert_MappingObject Method 
 

Appends the mapping object.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void Insert_MappingObject(
	MappingType mappingObject
)
```

**VB**<br />
``` VB
Public Sub Insert_MappingObject ( 
	mappingObject As MappingType
)
```

**C++**<br />
``` C++
public:
void Insert_MappingObject(
	MappingType^ mappingObject
)
```

**J#**<br />
``` J#
public void Insert_MappingObject(
	MappingType mappingObject
)
```


#### Parameters
&nbsp;<dl><dt>mappingObject</dt><dd>Type: <a href="T_CAEX_ClassModel_MappingType">CAEX_ClassModel.MappingType</a><br />The mapping object.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A MappingObject node is already existent. It is not allowed to add more than one MappingObject node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SupportedRoleClassType">SupportedRoleClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />