# InternalElementType.Insert_RoleRequirements Method 
 

Inserting a RoleRequirement to this InternalElement. An exception is thrown if a RoleRequirements is already existent.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void Insert_RoleRequirements(
	RoleRequirementsType roleRequirement
)
```

**VB**<br />
``` VB
Public Sub Insert_RoleRequirements ( 
	roleRequirement As RoleRequirementsType
)
```

**C++**<br />
``` C++
public:
void Insert_RoleRequirements(
	RoleRequirementsType^ roleRequirement
)
```

**J#**<br />
``` J#
public void Insert_RoleRequirements(
	RoleRequirementsType roleRequirement
)
```


#### Parameters
&nbsp;<dl><dt>roleRequirement</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleRequirementsType">CAEX_ClassModel.RoleRequirementsType</a><br />The RoleRequirement ot insert</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A RoleRequirements node is already existent. It is not allowed to add more than one RoleRequirements node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />