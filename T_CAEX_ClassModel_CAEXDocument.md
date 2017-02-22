# CAEXDocument Class
 

Class CAEXDocument is the CAEX-Wrapper for a CAEX-XmlDocument. The CAEXDocument alway has a <a href="P_CAEX_ClassModel_CAEXDocument_CAEXFile">CAEXFile</a> Property, containing the wrapped Root Node of the CAEX-XmlDocument. The CAEXDocument also provides access to CAEX-Element Dictionaries <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> which can be used for key-based fast access to CAEX-Elements. These Tables are also used for Document Validation.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;CAEX_ClassModel.CAEXDocument<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class CAEXDocument : IDisposable
```

**VB**<br />
``` VB
Public Class CAEXDocument
	Implements IDisposable
```

**C++**<br />
``` C++
public ref class CAEXDocument : IDisposable
```

**J#**<br />
``` J#
public class CAEXDocument implements IDisposable
```

The CAEXDocument type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument__ctor">CAEXDocument</a></td><td>
Initializes a new instance of the CAEXDocument class.</td></tr></table>&nbsp;
<a href="#caexdocument-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_CAEXFile">CAEXFile</a></td><td>
This is the root element of a CAEX file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_CurrentDocument">CurrentDocument</a></td><td>
Gets or sets the current document.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a></td><td>
Gets the referenced documents of this instance. Referenced Documents are all documents, which are referenced in an ExternalReference and loaded from externalReferences. The referenced documents can be loaded with <a href="M_CAEX_ClassModel_ExternalReferenceType_LoadOrGetReferencedDocument">LoadOrGetReferencedDocument()</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a></td><td>
Gets the Tables for fast access to CAEX-Elements. These Tables are also used for the Document Validation. To validate a Document, all Tables have to be updated, if they are not permanently managed, with a call to <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a>. For permanent Administration the methods <a href="M_CAEX_ClassModel_Validation_CAEXTables_AddCAEXObject">AddCAEXObject(CAEXBasicObject, Boolean)</a> and <a href="M_CAEX_ClassModel_Validation_CAEXTables_RemoveCAEXObject">RemoveCAEXObject(CAEXBasicObject, Boolean)</a> can be used.</td></tr></table>&nbsp;
<a href="#caexdocument-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_CaexDocument">CaexDocument</a></td><td>
Gets the CAEXDocument, which is a Wrapper around the specified XmlDocument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_Dispose">Dispose</a></td><td>
Führt anwendungsspezifische Aufgaben durch, die mit der Freigabe, der Zurückgabe oder dem Zurücksetzen von nicht verwalteten Ressourcen zusammenhängen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_LoadFromBinary">LoadFromBinary</a></td><td>
Loading a CAEX file from the specified Byte-Array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_LoadFromFile">LoadFromFile</a></td><td>
Loading an CAEX file from the specified location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_LoadFromStream">LoadFromStream</a></td><td>
A CAEX_ClassModel is loaded from an Input-Stream with UTF8-Encoding</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_LoadFromString">LoadFromString</a></td><td>
Loading an CAEX file from the specified string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_New_CAEXDocument">New_CAEXDocument</a></td><td>
Creation of a new CAEX file. The CAEX root element CAEXFile is automatically added to the document. Also adds Additional Information "AutomationMLVersion=2.0"</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_Repair">Repair</a></td><td>
Repairs the specified validated element. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_SaveToByteArray">SaveToByteArray</a></td><td>
gets a Byte Array, containing the current document's xml with UT8 Encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_SaveToFile">SaveToFile</a></td><td>
Saves the current document to the specified file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_SaveToStream">SaveToStream</a></td><td>
gets a binary Stream, containing the current document's xml with UT8 Encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_SaveToString">SaveToString</a></td><td>
Returns a String, containing the current document's xml text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_TablesForDocument">TablesForDocument</a></td><td>
Gets the Tables for the CAEXDocument, which is a Wrapper around the specified XmlDocument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_ValidateAll">ValidateAll</a></td><td>
Get Validation Information for all elements, which have validation issues. The <a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement</a> provides detailed information about available Repair Options and an additional Information Text. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_ValidateIDsAndNames">ValidateIDsAndNames</a></td><td>
Gets all MetaData-Validation Occurrences, all ID-Validation Occurrences and all Path-Validation Occurrences. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXDocument_ValidateReferences">ValidateReferences</a></td><td>
Validates all references to CAEX-Objects via an ID-Attribute or a CAEX-Path. This Method will block, if any Update-Tasks are pending in the <a href="P_CAEX_ClassModel_CAEXDocument_Tables">Tables</a> Instance.</td></tr></table>&nbsp;
<a href="#caexdocument-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_CheckFastMultipleIDs">CheckFastMultipleIDs</a></td><td>
Performs a document wide validation check across all object instances - missing vendor specific meta information - missing or wrong schema location - wrong schema name - double IDs - missing IDs - double names - warning if forbidden characters are used which are @ : and / - checks existence of all external files Validates this CAEX document against missing or double ID's, missing vendor specific meta information, wrong schema name, wrong schema location Works very fast based on Hash Tables instead of XPath.
 (Defined by <a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_CheckFastReferenceConsistency">CheckFastReferenceConsistency</a></td><td>
Performs a document wide reference related consistency check across all Hierarchies and Libraries - checks existence of all references - checks existence of all external files - checks validity of all internal links - only works within the current CAEX document, does not perform a merge - works very fast based on Hash Tables instead of XPath
 (Defined by <a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom">ClassIsDerivedFrom</a></td><td>
Determines, if the class, specified with the given class path is directly or indirectly (across multiple generations) a descendant of the class, which is uniquely identified with the specified baseClass path. The base class path or the referenced class path may contain alias identifiers. If alias identifiers are present, the method tries to load the externally referenced document. If a referenced document is loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path
 (Defined by <a href="T_AMLEngineExtensions_ExternalReferenceDocumentExtensions">ExternalReferenceDocumentExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_Container_AMLContainerExtension_CreateAMLSelfContainingContainerWithAllReferencesResolved">CreateAMLSelfContainingContainerWithAllReferencesResolved</a></td><td>
Creates an AutomationML self containing container <a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a> for the specified document. The document is used as the root part of the container. The container will contain all documents, which are referenced from the specified aml document. Referenced documents are retrieved from external references and external interfaces, which have a RefUri Attribute. All RefUri Attributes in the document are changed to relative uris. The relative uris are made relative to the specified containerPath.
 (Defined by <a href="T_AML_Container_AMLContainerExtension">AMLContainerExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_DisposeCutPoints">DisposeCutPoints</a></td><td>
Free internal data structures.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetFileNamePath">GetFileNamePath</a></td><td>
Retrieves the file name including full path out of the CAEX document.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_MakeExternalReferencesRelative">MakeExternalReferencesRelative()</a></td><td>Overloaded.  
makes all absolute pathes of external reference relative
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_MakeExternalReferencesRelative_1">MakeExternalReferencesRelative(String)</a></td><td>Overloaded.  
makes all absolute pathes of external reference relative
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Merge">Merge</a></td><td>
Tries to get the absolute path of an CAEX doc and than merges all referenced AMLs into one. The path is examined by looking at 1. The xml document properties 2. The CAEXFile - FileName attribute
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ConsistencyCheckExtensions_RepairCAEXDoc">RepairCAEXDoc</a></td><td>
Repairs this CAEX document against missing or double ID's, missing vendor specific meta information, wrong schema name, wrong schema location
 (Defined by <a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SaveSplitModelParts">SaveSplitModelParts(String, Boolean, Boolean)</a></td><td>Overloaded.  
Split a model at defined split points, insert the appropriate ExternalReferences and proxy objects, save each of the parts split off and the remainder separately to file, and re-merge the parts split off for further processing as a whole, removing unneeded ExternalReferences again. Returns true if no error occurs.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SaveSplitModelParts_1">SaveSplitModelParts(String, Boolean, Boolean, List(String))</a></td><td>Overloaded.  
Split a model at defined split points, insert the appropriate ExternalReferences and proxy objects, save each of the parts split off and the remainder separately to file, and re-merge the parts split off for further processing as a whole, removing unneeded ExternalReferences again.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_Container_AMLContainerExtension_Uris">Uris</a></td><td>
Returns an enumeration of all Uris, which are found in the specified document. This is a utility method to localize referenced files, which may be part of an AutomationML container. The Method uses the Tables of the CAEXDocument. Please ensure, that the tables are updated before you use this method.
 (Defined by <a href="T_AML_Container_AMLContainerExtension">AMLContainerExtension</a>.)</td></tr></table>&nbsp;
<a href="#caexdocument-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />