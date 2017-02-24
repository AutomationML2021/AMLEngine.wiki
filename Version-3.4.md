# Version 3.5

Version 3.5.0 was released on 21.02.2017



## Changes in Version 3.5.0
&nbsp;<ul><li>
Supported features documented in AutomationML Best Practice Recommendations (BPRs)
&nbsp;<ul><li>
BPR: AutomationML Container (October 2015)


<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a></li><li>
BPR: Modelling of List Attributes in AutomationML (January 2016)


<a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a></li><li>
BPR: ExternalDataReference (July 2016)


<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a></li><li>
BPR: Naming of related Documents and their Versions (December 2016)


<a href="T_AML_DocumentVersion_DocumentVersions">DocumentVersions</a></li></ul></li></ul>

## Changes in Version 3.4.8
&nbsp;<ul><li>
Using the AutomationML container


The Method: <a href="M_AML_Container_AMLContainerExtension_CreateAMLSelfContainingContainerWithAllReferencesResolved">CreateAMLSelfContainingContainerWithAllReferencesResolved</a> has an additional optional parameter. It is possible to provide the content of a referenced document via a callback method, returning a data stream.</li><li>
Generation and Recognition of CAEXPath


A false behavior of the Method <a href="M_CAEX_ClassModel_CAEXBasicObject_CAEXPath">CAEXPath</a> has been corrected. If an element in the path has a name, containing a CAEX-Path-Separator not only the path-part related to this name but all path-parts are enclosed in square brackets.


It is allowed to enclose path-parts of a path in square brackets, even if no CAEX-Path-Separator occures in any element name.


If an elment name in the path contains square brackets these are escaped in a path, even if no CAEX-Path-Separator occures in the element name.</li></ul>

## Changes in Version 3.4.5
&nbsp;<ul><li>
Introducing the AutomationML container
&nbsp;<ul><li>
The AutomationML container is a new concept, presented by the AutomationML e.V. within its best practice recommendation series, to store multiple documents, which can be related to an AutomationML document in a single packed and zipped file or stream resource.


An AutomationML container can be defined with the <a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a> class and the provided methods.</li><li>
A first utility method to create a self contained AutomationML container from a CAEXDocument is implemented as a CAEXDocument extension method in <a href="T_AML_Container_AMLContainerExtension">AMLContainerExtension</a>.</li></ul></li><li>
Better support to deal with external referenced documents.
&nbsp;<ul><li>
New Method to load an externaly referenced document, whithout merging it: <a href="M_CAEX_ClassModel_ExternalReferenceType_LoadOrGetReferencedDocument">LoadOrGetReferencedDocument()</a>.</li><li>
Enumeration Property to get all referenced documents which have to be loaded before: <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a>.</li><li>
Browsing inheritance trees, even if parts of the tree are in external documents, referenced by alias: <a href="Overload_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom">ClassIsDerivedFrom</a></li><li>
Get inheritance information for any standardized AutomationML role class or interface class, even if parts of the inheritance tree are in external documents, referenced by alias:
&nbsp;<ul style="list-style-type: none; padding-left: 20px;"><li><a href="T_AMLEngineExtensions_AutomationMLInterfaceClassLib">AutomationMLInterfaceClassLib</a></li><li><a href="T_AMLEngineExtensions_AutomationMLBaseRoleClassLib">AutomationMLBaseRoleClassLib</a></li></ul></li></ul></li></ul>

## See Also


#### Other Resources
<a href="Version history">Version History</a><br />