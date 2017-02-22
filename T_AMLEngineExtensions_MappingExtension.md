# MappingExtension Class
 

Specific Extensions for Mappings


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.MappingExtension<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class MappingExtension
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class MappingExtension
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class MappingExtension abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class MappingExtension
```

The MappingExtension type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_FindCaexObjectByName">FindCaexObjectByName</a></td><td>
Find a Caex-Object by Name in the provided Collection of CAEXObjects</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetAllInternalElementsDeep">GetAllInternalElementsDeep</a></td><td>
Gets all Internal Elements of a SystemUnitClass and its SubElements</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetAllPropertySetElementsDeep">GetAllPropertySetElementsDeep</a></td><td>
Get all InternalElements of the SystemUnitClass, which are PropertySets, regardless of there nesting level</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetOwnAndDerivedAttributes">GetOwnAndDerivedAttributes</a></td><td>
Get all Attributes of the CAEXObjects, including all own and derived attributes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_HasMappingToSystemUnitAttribute">HasMappingToSystemUnitAttribute</a></td><td>
An InternalElement is searched for a MappingObject, which has an AttributeNameMapping with a SystemUnitAttributeName, which is equal to the name of the input attribute</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_InternalElementDirectlyMappsToSystemUnitClass">InternalElementDirectlyMappsToSystemUnitClass</a></td><td>
Test, if an InternalElements RoleRequirement ist directly supported from any SupportedRole of the SystemUnitClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_InternalElementMappsToSystemUnitClassWithAncestorRole">InternalElementMappsToSystemUnitClassWithAncestorRole</a></td><td>
Test, if an InternalElements RoleRequirement is supported from any SupportedRole of the SystemUnitClass and the SupportedRole is an Ancestor of the Required Role. The returned result is the Ancestor Generation of the Supported Role (-1=no Ancestor, 0=Identical, 1=Parent, 2=GrandParent, ...)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_IsPropertySetElement">IsPropertySetElement</a></td><td>
An InternalElement is checked, whether its required role is derived from the AutomationML PropertySet RoleClass. This RoleClass is identified via its Path which should be <a href="F_AMLEngineExtensions_MappingExtension_AutomationMLPropertySetRoleClassReference">AutomationMLPropertySetRoleClassReference</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_IsPropertySetRoleClass">IsPropertySetRoleClass</a></td><td>
This Methods tests. if a role class is derived from the AutomationMLBaseRoleClass - PropertySet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_PropertySetAttributeMapping">PropertySetAttributeMapping</a></td><td>
This Extension Methods performs a search on the systemUnitClass and its elements for any InternalElement with an assigned PropertySet and an assigned MappingObject and AttributeNameMapping, which has a SystemUnitAttributeName, which maps to the Name of the input attribute. It returns the InternalElement Object, if it is found, otherwise the result is null</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_MappingExtension_RoleRequirementIsSupportedBySystemUnitClass">RoleRequirementIsSupportedBySystemUnitClass</a></td><td>
Test, if RoleRequirement ist directly supported from any SupportedRole of the SystemUnitClass</td></tr></table>&nbsp;
<a href="#mappingextension-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AMLEngineExtensions_MappingExtension_AutomationMLPropertySetRoleClassReference">AutomationMLPropertySetRoleClassReference</a></td><td>
the Reference for the standard PropertySet RoleClass in AutomationML</td></tr></table>&nbsp;
<a href="#mappingextension-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />