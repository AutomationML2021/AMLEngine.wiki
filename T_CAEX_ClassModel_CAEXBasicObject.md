# CAEXBasicObject Class
 

User extensions to the automatic generated class CAEXBasicObject contained in CAEX_ClassModel

Class CAEXBasicObject.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;TypeBase<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.CAEXBasicObject<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class CAEXBasicObject : TypeBase
```

**VB**<br />
``` VB
Public Class CAEXBasicObject
	Inherits TypeBase
```

**C++**<br />
``` C++
public ref class CAEXBasicObject : public TypeBase
```

**J#**<br />
``` J#
public class CAEXBasicObject extends TypeBase
```

The CAEXBasicObject type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject__ctor">CAEXBasicObject</a></td><td>
Initializes a new instance of the CAEXBasicObject class.</td></tr></table>&nbsp;
<a href="#caexbasicobject-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Copyright">Copyright</a></td><td>
Get the CopyrightType of this header object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Description">Description</a></td><td>
Get the description of this object. The returned object is null when no description element is found!</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Node</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_StaticInfo">StaticInfo</a></td><td>
Gets the static information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Version">Version</a></td><td>
Get the VersionType of this header object.</td></tr></table>&nbsp;
<a href="#caexbasicobject-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CAEXPath">CAEXPath</a></td><td>
Get the path to this in the object tree. For all objects, it returns the XML full Node Path except for Interface instances, then it returns GUID:InterfaceName.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children">Children(Type)</a></td><td>
Gets all Children of this instance which are of the specified childrenType. This returns only the direct Children.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children_1">Children(Type, Func(XmlNode, CAEXBasicObject))</a></td><td>
Gets all Children of this instance which are of the specified childrenType. This returns only the direct Children.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children__1">Children(T)()</a></td><td>
Gets all Children of this instance which are of Type T. This returns only the direct Children.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children__1_1">Children(T)(Func(XmlNode, T))</a></td><td>
Gets all Children of this instance which are of Type T. This returns only the direct Children.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_clone">clone</a></td><td>
Create a clone of this object via reflection. The underlying XMLNode is normally cloned and a new instance of this class is created via Activator.CreateInstance with the cloned xml node. If an object of type InternalElement should be cloned, the method create_unique copy is called instead of using reflection to automatically get new GUIDs assigned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CloneNode">CloneNode(Boolean)</a></td><td>
Clones the node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CloneNode_1">CloneNode(Boolean, Boolean)</a></td><td>
Clones the node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_ConsistencyCheck_ClassReference">ConsistencyCheck_ClassReference</a></td><td>
Check if the given classPath is a valid path to an existent class in the AML file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CountElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CreateAltovaWrapper">CreateAltovaWrapper</a></td><td>
Creates CAEX object out of an XML node, returning the altova base type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CreateCAEXWrapper">CreateCAEXWrapper(XmlNode)</a></td><td>
creates CAEX object out of an XML node, returning CaexBasicObject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CreateCAEXWrapper__1">CreateCAEXWrapper(T)(XmlNode)</a></td><td>
Creates the caex wrapper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CreateUniqueName__1">CreateUniqueName(T)</a></td><td>
create a unique name for a new element in a collection</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants(Type)</a></td><td>
Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants_1">Descendants(Type, Func(XmlNode, CAEXBasicObject))</a></td><td>
Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1">Descendants(T)()</a></td><td>
Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1_1">Descendants(T)(Func(XmlNode, T))</a></td><td>
Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Equals">Equals</a></td><td>
Determines, if the specified Object and the current Object are equal.
 (Overrides TypeBase.Equals(Object).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_findInternalElement">findInternalElement</a></td><td>
Resolve a reference to an InternalElement and return the referenced element if found. Use FindFastByID for speed optimizations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_FirstAncestor__1">FirstAncestor(T)</a></td><td>
Gets the first ancestor of the specified type for this CaexObject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementFirst</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementLast</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getFullNodePath">getFullNodePath</a></td><td>
Getting the full path from document root to the specified XmlNode. As name of an XmlNode is the value of the contained attribute "name" taken. Hierarchies are separated via the path separator (slash '/'). The name of the document root element CAEXFile is not contained in the path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides TypeBase.GetHashCode().)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getLastAttributeNode">getLastAttributeNode</a></td><td> **Obsolete. **
Gets the last attribute node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getLastHeaderNode">getLastHeaderNode</a></td><td>
This methods returns the last XmlNode of this CAEX basic object according to the element order given by the CAEX schema. In this context "last" describes the element that is at the end of this header elements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetParent">GetParent</a></td><td>
This method returns the parent CAEXBasicObject of the current CAEXBasicObject.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedClass">getReferencedClass</a></td><td>
Getting the XmlNode for a class path. Use FindFastByPath for speed optimizations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedGUID">getReferencedGUID</a></td><td>
Parsing a string of form GUID:Interface and returning the GUID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedInterfaceClass">getReferencedInterfaceClass</a></td><td>
Getting a referenced InterfaceClass. Use FindFastByPath for speed optimizations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedInterfaceName">getReferencedInterfaceName</a></td><td>
Getting the name of the referenced Interface. Use FindFastByPath for speed optimizations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedRoleClass">getReferencedRoleClass</a></td><td>
Getting a referenced RoleClass. Use FindFastByPath for speed optimizations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedSystemUnitClass">getReferencedSystemUnitClass</a></td><td>
Getting a referenced SystemUnitClass. Use FindFastByPath for speed optimizations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetReferenceHierarchy__1">GetReferenceHierarchy(T)</a></td><td>
Getting the reference hierarchy. hierarchy is build up as a queue. the most specialized class is first one in queue</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Insert_TypeBaseElement">Insert_TypeBaseElement</a></td><td>
Generic method to insert an element of type TypeBase in this object. This method could be declared as abstract, but then all inherited classes have to implement this method but not all inherited classes use this method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_AdditionalInformation">New_AdditionalInformation</a></td><td>
Adding a new AdditionalInformation node to this basic object. It is allowed to insert more than one AdditionalInformation node</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Copyright">New_Copyright</a></td><td>
Adding an new Copyright node to this object. If a Copyright node is already existent when calling this method an exception is thrown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Description">New_Description</a></td><td>
Creating a new description element. An exception is thrown when a description element is already present.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Revision">New_Revision</a></td><td>
Creating a new revision element. According to CAEX schema each revision element must contain at least the two sub elements "RevisionDate" and "AuthorName". They are created with this revision object. The sibling order according to the CAEX Schema is preserved in that way, that revision nodes are always inserted nodes of type VersionType</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Version">New_Version</a></td><td>
Creating a new version element. An exception is thrown when a version element is already present. The sibling order according to the CAEX Schema is preserved in that way, that version nodes are always inserted after nodes of type DescriptionType</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_RemoveHeader">RemoveHeader</a></td><td>
Removing all header elements from this basic object</td></tr></table>&nbsp;
<a href="#caexbasicobject-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_AdditionalInformation">AdditionalInformation</a></td><td>
The additional information</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_ChangeMode">ChangeMode</a></td><td>
The change mode</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_NAME_ATTRIBUTE">NAME_ATTRIBUTE</a></td><td>
The name of the "Name" attribute</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_PATH_SEPARATOR">PATH_SEPARATOR</a></td><td>
the separator sign used for separations in path hierarchies</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_Revision">Revision</a></td><td>
The revision</td></tr></table>&nbsp;
<a href="#caexbasicobject-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard</a></td><td>
Copies the XML node's outer xml text to the clipboard. The Data format string is set to "CAEX".
 (Defined by <a href="T_AMLEngineExtensions_AutomationMLClipboard">AutomationMLClipboard</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByID">FindByID(String)</a></td><td>Overloaded.  
Searches an object starting from the given CAEXBasicObject that has the given ID, the expected type must be casted in the source code. This search bases on XPath and is slow.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByID__1">FindByID(T)(String)</a></td><td>Overloaded.  
Searches an object starting from the given CAEXBasicObject that has the given ID, the expected type must be given in angle brackets.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByXPath">FindByXPath(String)</a></td><td>Overloaded.  
Searches a CAEXBasicObject from the given xPath, you must cast the returned CAEXBasicObject into the type you expect. The search bases on XPath and is slow. For speed optimization, use FindFastByPath instead. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByXPath__1">FindByXPath(T)(String)</a></td><td>Overloaded.  
Searches a CAEXBasicObject from the given xPath, the type must be given in angle brackets. The search bases on XPath and is slow. For speed optimization, use FindFastByPath instead. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAncestors__1">GetAncestors(T)</a></td><td>
Gets all Ancestors in the Hierarchy of the specified Caex-Object, which are of Type T
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetChangeMode">GetChangeMode</a></td><td>
Returns the change mode out of the given CAEXBasicObject.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetClassLibrary__1">GetClassLibrary(T)</a></td><td>
Enables every CAEXBasicObject, to get its class Library. You must specify the type of the ClassLibrary-Type that you expect.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetLibraryOfCaexObject">GetLibraryOfCaexObject</a></td><td>
Gets the library of any caex object.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetParent">GetParent()</a></td><td>Overloaded.  
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must cast the result in your own code.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetParent__1">GetParent(T)()</a></td><td>Overloaded.  
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must specify the type of the CAEX_ClassModel type that you exspect.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetParentNodeName">GetParentNodeName</a></td><td>
Returns the AML node name of the parent
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Name">Name</a></td><td>
Get the Name of the specified object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_SpecificExtensions_New_Revision">New_Revision</a></td><td>
Creates a new Revision object including dataTime and AuthorName
 (Defined by <a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_OwnerDocument">OwnerDocument</a></td><td>
returns a CAEXDocument of an XML node
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Remove">Remove</a></td><td>
Deletes the object from the AML document.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetChangeMode">SetChangeMode</a></td><td>
Sets or removes the change mode of the given CAEXBasicObject.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr></table>&nbsp;
<a href="#caexbasicobject-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;TypeBase<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.CAEXBasicObject<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_AttributeNameMappingType">CAEX_ClassModel.AttributeNameMappingType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_AttributeValueRequirementType">CAEX_ClassModel.AttributeValueRequirementType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_ExternalReferenceType">CAEX_ClassModel.ExternalReferenceType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_InterfaceNameMappingType">CAEX_ClassModel.InterfaceNameMappingType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_MappingType">CAEX_ClassModel.MappingType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_RefSemanticType">CAEX_ClassModel.RefSemanticType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_RevisionType">CAEX_ClassModel.RevisionType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_RoleRequirementsType">CAEX_ClassModel.RoleRequirementsType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_SupportedRoleClassType">CAEX_ClassModel.SupportedRoleClassType</a><br />