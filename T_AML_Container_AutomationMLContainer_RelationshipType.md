# AutomationMLContainer.RelationshipType Class
 

Class RelationshipType describes the distinguished package part relationship types. This class cannot be inherited.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AML.Container.AutomationMLContainer.RelationshipType<br />
**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class RelationshipType
```

**VB**<br />
``` VB
Public NotInheritable Class RelationshipType
```

**C++**<br />
``` C++
public ref class RelationshipType sealed
```

**J#**<br />
``` J#
public final class RelationshipType
```

The AutomationMLContainer.RelationshipType type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_AML_Container_AutomationMLContainer_RelationshipType_MimeType">MimeType</a></td><td>
Gets the mime type of the relationship</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_AML_Container_AutomationMLContainer_RelationshipType_Name">Name</a></td><td>
Gets the name of the relationship.</td></tr></table>&nbsp;
<a href="#automationmlcontainer.relationshiptype-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AML_Container_AutomationMLContainer_RelationshipType_GetAnyContent">GetAnyContent</a></td><td>
Creates a RelationshipType for any content. If no mime type is defined, the relationship type <a href="F_AML_Container_AutomationMLContainer_RelationshipType_AnyContent">AnyContent</a> is used.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_AML_Container_AutomationMLContainer_RelationshipType_ToString">ToString</a></td><td>
Returns the <a href="P_AML_Container_AutomationMLContainer_RelationshipType_Name">Name</a> as the string representation of this instance.
 (Overrides Object.ToString().)</td></tr></table>&nbsp;
<a href="#automationmlcontainer.relationshiptype-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_AnyContent">AnyContent</a></td><td>
relationship type for package to part or root part to part relations to any content.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_CAEXSchema">CAEXSchema</a></td><td>
relationship type for package to part relation to the caex schema part.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_Collada">Collada</a></td><td>
relationship type for package to part or root part to part relations to a collada part.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_ColladaSchema">ColladaSchema</a></td><td>
relationship type for package to part relation to the collada schema.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_Library">Library</a></td><td>
relationship type for package to part or root part to part relations to a part, containing an AutomationML library.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_PLCopenXml">PLCopenXml</a></td><td>
relationship type for package to part or root part to part relations to a PLCopenXml part.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_PLCopenXmlSchema">PLCopenXmlSchema</a></td><td>
relationship type for package to part relation to the PLCopenXml schema.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_AML_Container_AutomationMLContainer_RelationshipType_Root">Root</a></td><td>
relationship type for the package to part relation to the part containing the root document.</td></tr></table>&nbsp;
<a href="#automationmlcontainer.relationshiptype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AML_Container">AML.Container Namespace</a><br />