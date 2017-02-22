# AutomationMLContainer.GetPartsByRelationShipType Method 
 

Returns an enumeration of all parts with the given relationship type from the package.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<PackagePart> GetPartsByRelationShipType(
	AutomationMLContainer.RelationshipType relationShipType
)
```

**VB**<br />
``` VB
Public Function GetPartsByRelationShipType ( 
	relationShipType As AutomationMLContainer.RelationshipType
) As IEnumerable(Of PackagePart)
```

**C++**<br />
``` C++
public:
IEnumerable<PackagePart^>^ GetPartsByRelationShipType(
	AutomationMLContainer.RelationshipType^ relationShipType
)
```

**J#**<br />
``` J#
public IEnumerable<PackagePart> GetPartsByRelationShipType(
	AutomationMLContainer.RelationshipType relationShipType
)
```


#### Parameters
&nbsp;<dl><dt>relationShipType</dt><dd>Type: <a href="T_AML_Container_AutomationMLContainer_RelationshipType">AML.Container.AutomationMLContainer.RelationshipType</a><br />The relationship type.</dd></dl>

#### Return Value
Type: IEnumerable(PackagePart)<br />IEnumerable<PackagePart>.

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />