# SupportedRoleClassType.New_MappingObject Method 
 

Adding a new MappingObject element to this SupportedRoleClass. It is only allowed to add one RoleRequirements node.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public MappingType New_MappingObject()
```

**VB**<br />
``` VB
Public Function New_MappingObject As MappingType
```

**C++**<br />
``` C++
public:
MappingType^ New_MappingObject()
```

**J#**<br />
``` J#
public MappingType New_MappingObject()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_MappingType">MappingType</a><br />The new MappingObject element

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A MappingObject node is already existent. It is not allowed to add more than one MappingObject node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SupportedRoleClassType">SupportedRoleClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />