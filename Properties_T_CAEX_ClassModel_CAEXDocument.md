# CAEXDocument Properties
 

The <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_CAEXFile">CAEXFile</a></td><td>
This is the root element of a CAEX file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_CurrentDocument">CurrentDocument</a></td><td>
Gets or sets the current document.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a></td><td>
Gets the referenced documents of this instance. Referenced Documents are all documents, which are referenced in an ExternalReference and loaded from externalReferences. The referenced documents can be loaded with <a href="M_CAEX_ClassModel_ExternalReferenceType_LoadOrGetReferencedDocument">LoadOrGetReferencedDocument()</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a></td><td>
Gets the Tables for fast access to CAEX-Elements. These Tables are also used for the Document Validation. To validate a Document, all Tables have to be updated, if they are not permanently managed, with a call to <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a>. For permanent Administration the methods <a href="M_CAEX_ClassModel_Validation_CAEXTables_AddCAEXObject">AddCAEXObject(CAEXBasicObject, Boolean)</a> and <a href="M_CAEX_ClassModel_Validation_CAEXTables_RemoveCAEXObject">RemoveCAEXObject(CAEXBasicObject, Boolean)</a> can be used.</td></tr></table>&nbsp;
<a href="#caexdocument-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />