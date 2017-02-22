# InternalElementType.New_RoleRequirements Method (String)
 

New_s the role requirements.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public RoleRequirementsType New_RoleRequirements(
	string roleClassPath
)
```

**VB**<br />
``` VB
Public Function New_RoleRequirements ( 
	roleClassPath As String
) As RoleRequirementsType
```

**C++**<br />
``` C++
public:
RoleRequirementsType^ New_RoleRequirements(
	String^ roleClassPath
)
```

**J#**<br />
``` J#
public RoleRequirementsType New_RoleRequirements(
	String roleClassPath
)
```


#### Parameters
&nbsp;<dl><dt>roleClassPath</dt><dd>Type: System.String<br />The role class path.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_RoleRequirementsType">RoleRequirementsType</a><br />RoleRequirementsType.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A RoleRequirements node is already existent. It is not allowed to add more than one RoleRequirements node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="Overload_CAEX_ClassModel_InternalElementType_New_RoleRequirements">New_RoleRequirements Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />