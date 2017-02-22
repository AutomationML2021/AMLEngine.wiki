# ActionExtensions Class
 

Helper class containing methods for the enumeration of element collections of CAEXObjects and calling actions on each child element


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.ActionExtensions<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class ActionExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ActionExtensions
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class ActionExtensions abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class ActionExtensions
```

The ActionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_FirstOrDefaultFromMany__1">FirstOrDefaultFromMany(T)</a></td><td>
Enumerate and call predicate on each Object in the Tree (this method performs a recursive descent ) until the predicate is true, then it returns with the found element .</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachCAEXBasicObject__1">ForEachCAEXBasicObject(T)(IEnumerable(T), Action(T))</a></td><td>
Enumerate and call action on each CAEXBasicObject in the source collection</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachCAEXBasicObject__1_1">ForEachCAEXBasicObject(T)(IEnumerable(T), Action(T), Predicate(T))</a></td><td>
Enumerate and call action on each CAEXBasicObject in the source collection for which a given predicate is true</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachExternalInterface">ForEachExternalInterface</a></td><td>
perform an action on each External Interface in the systemunitClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachInstanceHierarchy">ForEachInstanceHierarchy</a></td><td>
perform an action on each InstanceHierarchy in the CaexFile</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachInterfaceClass">ForEachInterfaceClass</a></td><td>
perform an action on each child-interfaceClass in the interfaceClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachInterfaceClassLib">ForEachInterfaceClassLib</a></td><td>
perform an action on each InterfaceClassLib in the CaexFile</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachInternalElement">ForEachInternalElement</a></td><td>
perform an action on each InternalElement Child in the systemunitClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachRequiredRoleClass">ForEachRequiredRoleClass</a></td><td>
perform an action on each RoleRequirement in the internalElement</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachRoleClass">ForEachRoleClass</a></td><td>
perform an action on each RoleClass-Child in the RoleClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachRoleClassLib">ForEachRoleClassLib</a></td><td>
perform an action on each RoleClassLib in the CaexFile</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachSupportedRoleClass">ForEachSupportedRoleClass</a></td><td>
perform an action on each supported RoleClass in the systemUnitClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachSystemUnitClass">ForEachSystemUnitClass</a></td><td>
perform an action on each SystemUnitClass - Child in the systemUnitClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachSystemUnitClassLib">ForEachSystemUnitClassLib</a></td><td>
perform an action on each SystemUnitClassLib in the CaexFile</td></tr></table>&nbsp;
<a href="#actionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />