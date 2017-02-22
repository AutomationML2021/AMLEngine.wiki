# InternalElementType.New_RoleRequirements Method 
 

Adding a new RoleRequirements element to this InternalElement. It is only allowed to add one RoleRequirements node.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public RoleRequirementsType New_RoleRequirements()
```

**VB**<br />
``` VB
Public Function New_RoleRequirements As RoleRequirementsType
```

**C++**<br />
``` C++
public:
RoleRequirementsType^ New_RoleRequirements()
```

**J#**<br />
``` J#
public RoleRequirementsType New_RoleRequirements()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_RoleRequirementsType">RoleRequirementsType</a><br />The new RoleRequirements element

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A RoleRequirements node is already existent. It is not allowed to add more than one RoleRequirements node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="Overload_CAEX_ClassModel_InternalElementType_New_RoleRequirements">New_RoleRequirements Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />