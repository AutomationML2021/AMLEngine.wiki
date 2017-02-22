# CaexObjectComparer Class
 

Caex Comparer Extension Methods and Result Dictionary


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.CaexObjectComparer<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class CaexObjectComparer
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class CaexObjectComparer
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class CaexObjectComparer abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class CaexObjectComparer
```

The CaexObjectComparer type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_AttributeEquals">AttributeEquals</a></td><td>
Compare two Attribute Types (CAEXPath, AttributeDataType, AttributeUnit, AttributeValue, Nested Attributes)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_AttributesEquals">AttributesEquals</a></td><td>
Compare all Attributes of two Objects with Attributes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_CaexEquals">CaexEquals</a></td><td>
Compare the CAEXPath of two CaexBasicObjects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_CaexObjectComparerResultString">CaexObjectComparerResultString</a></td><td>
Caexes the object comparer result string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_DifferentAttributeTypes">DifferentAttributeTypes</a></td><td>
Get all AttributeType - Tuples and the Compare-Result from the Compare Result-Dictionary with an AttributeDiff-Flag</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_DifferentInterfaceClassTypes">DifferentInterfaceClassTypes</a></td><td>
Get all InterfaceClassType - Tuples and the Compare-Result from the Compare Result-Dictionary with an InterfaceClassDiff-Flag</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_DifferentRoleClassTypes">DifferentRoleClassTypes</a></td><td>
Get all RoleClassType - Tuples and the Compare-Result from the Compare Result-Dictionary with a RoleClassDiff-Flag</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_InterfaceEquals">InterfaceEquals</a></td><td>
Comparing Interfaces (Attributes and CAEXPath)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_InternalElementEquals">InternalElementEquals</a></td><td>
Compare the the Attribute- and Interface-Definitions of two InternalElement Objects</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_ResetComparerResult">ResetComparerResult</a></td><td>
Reset the Result - Dictionary of the Comparer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_RoleClassEquals">RoleClassEquals</a></td><td>
Compare the CAEXPath(), the Attribute- and Interface-Definitions of two RoleClass Objects</td></tr></table>&nbsp;
<a href="#caexobjectcomparer-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AMLEngineExtensions_CaexObjectComparer_CaexComparedObjects">CaexComparedObjects</a></td><td>
Dictionary for Comparing Results</td></tr></table>&nbsp;
<a href="#caexobjectcomparer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />