# CAEXTables.MappingReferencesOfRoleReference Method 
 

returns the mapping elements, which are related to the specified role reference. The Relation is bound to any AttributeNameMapping or InterfaceNameMapping, which refers to an attribute or interface of the referenced role.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXBasicObject> MappingReferencesOfRoleReference(
	IObjectWithRoleReference roleReference
)
```

**VB**<br />
``` VB
Public Function MappingReferencesOfRoleReference ( 
	roleReference As IObjectWithRoleReference
) As IEnumerable(Of CAEXBasicObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXBasicObject^>^ MappingReferencesOfRoleReference(
	IObjectWithRoleReference^ roleReference
)
```

**J#**<br />
``` J#
public IEnumerable<CAEXBasicObject> MappingReferencesOfRoleReference(
	IObjectWithRoleReference roleReference
)
```


#### Parameters
&nbsp;<dl><dt>roleReference</dt><dd>Type: <a href="T_CAEX_ClassModel_IObjectWithRoleReference">CAEX_ClassModel.IObjectWithRoleReference</a><br />The role reference.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />IEnumerable<CAEXBasicObject>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />