# AMLContainerExtension Class
 

Class AMLContainerExtension provides utilities to create an AutomationML Container form a loaded CAEX Document.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AML.Container.AMLContainerExtension<br />
**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class AMLContainerExtension
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class AMLContainerExtension
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class AMLContainerExtension abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class AMLContainerExtension
```

The AMLContainerExtension type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AML_Container_AMLContainerExtension_CreateAMLSelfContainingContainerWithAllReferencesResolved">CreateAMLSelfContainingContainerWithAllReferencesResolved</a></td><td>
Creates an AutomationML self containing container <a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a> for the specified document. The document is used as the root part of the container. The container will contain all documents, which are referenced from the specified aml document. Referenced documents are retrieved from external references and external interfaces, which have a RefUri Attribute. All RefUri Attributes in the document are changed to relative uris. The relative uris are made relative to the specified containerPath.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AML_Container_AMLContainerExtension_Uris">Uris</a></td><td>
Returns an enumeration of all Uris, which are found in the specified document. This is a utility method to localize referenced files, which may be part of an AutomationML container. The Method uses the Tables of the CAEXDocument. Please ensure, that the tables are updated before you use this method.</td></tr></table>&nbsp;
<a href="#amlcontainerextension-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AML_Container">AML.Container Namespace</a><br />