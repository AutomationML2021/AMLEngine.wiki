# FacetType Class
 

Class FacetType provides extension methods for internal elements, which are facets


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;CAEX_ClassModel.AutomationMLObjects.FacetType<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class FacetType
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class FacetType
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class FacetType abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class FacetType
```

The FacetType type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_AssignedParentAttributes">AssignedParentAttributes</a></td><td>
Get the original parent attributes which are already assigned with the facet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_AssignedParentInterfaces">AssignedParentInterfaces</a></td><td>
Get the original parent interfaces which are already assigned with the facet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_Facet">Facet</a></td><td>
If the attribute is an attribute of a facet, the facet internal element is returned; otherwise `null` is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_FacetAttributes">FacetAttributes</a></td><td>
gets all facet attributes which can be related to the specified source attribute. if a relation is not defined, no elements are returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_FindAttributeWithPath">FindAttributeWithPath</a></td><td>
Tries to find an attribute among the attributes of the specified objectWithAttributes which is uniquely identified with the specified attribute path. The attribute path should be a concatenation of names of nested attributes - don't use the full node path to locate an attribute with this method <a href="P_CAEX_ClassModel_AttributeType_AttributePath">AttributePath</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasAssignedParentAttributes">HasAssignedParentAttributes</a></td><td>
Tests, if there are parent attributes which are already assigned with the facet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasAssignedParentInterfaces">HasAssignedParentInterfaces</a></td><td>
Tests, if there are parent interfaces which are already assigned with the facet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasAttributeOfParent">HasAttributeOfParent</a></td><td>
Determines whether the facet has this attribute of the parent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasInterfaceOfParent">HasInterfaceOfParent</a></td><td>
Determines whether the facet has this interface of the parent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasNotAssignedParentAttributes">HasNotAssignedParentAttributes</a></td><td>
Tests, if there are parent attributes which are yet not assigned with the facet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasNotAssignedParentInterfaces">HasNotAssignedParentInterfaces</a></td><td>
Tests, if there are parent interfaces which are yet not assigned with the facet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_IsFacetAttribute">IsFacetAttribute</a></td><td>
Determines, if the attribute is an attribute of a facet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_NotAssignedParentAttributes">NotAssignedParentAttributes</a></td><td>
Get the parent attributes which are yet not assigned with the facet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_NotAssignedParentInterfaces">NotAssignedParentInterfaces</a></td><td>
Get the parent interfaces which are yet not assigned with the facet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_SourceAttribute">SourceAttribute</a></td><td>
If the specified attribute is defined in a facet, the corresponding source attribute is returned. If the specified attribute is a sub attribute of an attribute, defined in a facet, the corresponding sub attribute of the source attribute is returned. If the specified attribute is not contained in a facet `null` is returned.</td></tr></table>&nbsp;
<a href="#facettype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_AutomationMLObjects">CAEX_ClassModel.AutomationMLObjects Namespace</a><br />