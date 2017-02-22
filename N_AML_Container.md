# AML.Container Namespace
 

The Namespace AML.Container contains classes and methods to construct, read and write AutomationML Container as it is described in the BPR 3 from Okctober 2015 (Version 1.0.0).


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_AML_Container_AMLContainerExtension">AMLContainerExtension</a></td><td>
Class AMLContainerExtension provides utilities to create an AutomationML Container form a loaded CAEX Document.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a></td><td>
Class AutomationMLContainer provides methods to save an AutomationML document and related documents which are needed for the interpretation or representation of AutomationML data into a single packed and zipped file. The various parts are assembled into this AutomationMLContainer. The Class provides methods to retrieve parts from a loaded container or for the assembly of parts into one single container. A Utility, to build a self containing container from a loaded CAEXDocument and the externaly referenced files, retrieved from the external references and ExternalInterface classes is defined in <a href="M_AML_Container_AMLContainerExtension_CreateAMLSelfContainingContainerWithAllReferencesResolved">CreateAMLSelfContainingContainerWithAllReferencesResolved(CAEXDocument, String, Func(String, String, Stream))</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_AML_Container_AutomationMLContainer_RelationshipType">AutomationMLContainer.RelationshipType</a></td><td>
Class RelationshipType describes the distinguished package part relationship types. This class cannot be inherited.</td></tr></table>&nbsp;
