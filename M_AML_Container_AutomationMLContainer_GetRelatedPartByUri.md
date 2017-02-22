# AutomationMLContainer.GetRelatedPartByUri Method 
 

Gets the related part by URI.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public PackagePart GetRelatedPartByUri(
	PackagePart part,
	Uri refUri,
	AutomationMLContainer.RelationshipType relationShipType
)
```

**VB**<br />
``` VB
Public Function GetRelatedPartByUri ( 
	part As PackagePart,
	refUri As Uri,
	relationShipType As AutomationMLContainer.RelationshipType
) As PackagePart
```

**C++**<br />
``` C++
public:
PackagePart^ GetRelatedPartByUri(
	PackagePart^ part, 
	Uri^ refUri, 
	AutomationMLContainer.RelationshipType^ relationShipType
)
```

**J#**<br />
``` J#
public PackagePart GetRelatedPartByUri(
	PackagePart part,
	Uri refUri,
	AutomationMLContainer.RelationshipType relationShipType
)
```


#### Parameters
&nbsp;<dl><dt>part</dt><dd>Type: System.IO.Packaging.PackagePart<br />The part.</dd><dt>refUri</dt><dd>Type: System.Uri<br />The reference URI.</dd><dt>relationShipType</dt><dd>Type: <a href="T_AML_Container_AutomationMLContainer_RelationshipType">AML.Container.AutomationMLContainer.RelationshipType</a><br />The relationship type.</dd></dl>

#### Return Value
Type: PackagePart<br />PackagePart.

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />