# AutomationMLContainer.GetRelationShipsByType Method 
 

Returns an enumeration of all releationships with the given relationship type.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<PackageRelationship> GetRelationShipsByType(
	AutomationMLContainer.RelationshipType relationType
)
```

**VB**<br />
``` VB
Public Function GetRelationShipsByType ( 
	relationType As AutomationMLContainer.RelationshipType
) As IEnumerable(Of PackageRelationship)
```

**C++**<br />
``` C++
public:
IEnumerable<PackageRelationship^>^ GetRelationShipsByType(
	AutomationMLContainer.RelationshipType^ relationType
)
```

**J#**<br />
``` J#
public IEnumerable<PackageRelationship> GetRelationShipsByType(
	AutomationMLContainer.RelationshipType relationType
)
```


#### Parameters
&nbsp;<dl><dt>relationType</dt><dd>Type: <a href="T_AML_Container_AutomationMLContainer_RelationshipType">AML.Container.AutomationMLContainer.RelationshipType</a><br />Type of the relation.</dd></dl>

#### Return Value
Type: IEnumerable(PackageRelationship)<br />IEnumerable<PackageRelationship>.

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />