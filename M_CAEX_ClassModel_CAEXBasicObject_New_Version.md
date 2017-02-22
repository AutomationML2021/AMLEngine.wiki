# CAEXBasicObject.New_Version Method 
 

Creating a new version element. An exception is thrown when a version element is already present. The sibling order according to the CAEX Schema is preserved in that way, that version nodes are always inserted after nodes of type DescriptionType

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public VersionType New_Version()
```

**VB**<br />
``` VB
Public Function New_Version As VersionType
```

**C++**<br />
``` C++
public:
virtual VersionType^ New_Version() sealed
```

**J#**<br />
``` J#
public final VersionType New_Version()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_VersionType">VersionType</a><br />A newly created VersionType element. An exception of type SchemaConformanceException is thrown when a version element is already present

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A version node is already existent. It is not allowed to add more than one version node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />