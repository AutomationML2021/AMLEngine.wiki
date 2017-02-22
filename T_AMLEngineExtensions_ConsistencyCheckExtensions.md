# ConsistencyCheckExtensions Class
 

Consistency check related extensions of the AMLEngine


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.ConsistencyCheckExtensions<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class ConsistencyCheckExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ConsistencyCheckExtensions
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class ConsistencyCheckExtensions abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class ConsistencyCheckExtensions
```

The ConsistencyCheckExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_CheckFastMultipleIDs">CheckFastMultipleIDs</a></td><td> **Obsolete. **
Performs a document wide validation check across all object instances - missing vendor specific meta information - missing or wrong schema location - wrong schema name - double IDs - missing IDs - double names - warning if forbidden characters are used which are @ : and / - checks existence of all external files Validates this CAEX document against missing or double ID's, missing vendor specific meta information, wrong schema name, wrong schema location Works very fast based on Hash Tables instead of XPath.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_CheckFastReferenceConsistency">CheckFastReferenceConsistency</a></td><td> **Obsolete. **
Performs a document wide reference related consistency check across all Hierarchies and Libraries - checks existence of all references - checks existence of all external files - checks validity of all internal links - only works within the current CAEX document, does not perform a merge - works very fast based on Hash Tables instead of XPath</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_NameIsUnique__1">NameIsUnique(T)</a></td><td>
Check if a CAEXObject has an assigned name which is not null or empty and if there is no other object in a list of CAEXObjects with an identical name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_RepairCAEXDoc">RepairCAEXDoc</a></td><td> **Obsolete. **
Repairs this CAEX document against missing or double ID's, missing vendor specific meta information, wrong schema name, wrong schema location</td></tr></table>&nbsp;
<a href="#consistencycheckextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />