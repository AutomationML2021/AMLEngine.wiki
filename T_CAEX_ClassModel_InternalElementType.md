# InternalElementType Class
 

Class InternalElementType.

Class InternalElementType.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;TypeBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.InternalElementType<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class InternalElementType : SystemUnitClassType
```

**VB**<br />
``` VB
Public Class InternalElementType
	Inherits SystemUnitClassType
```

**C++**<br />
``` C++
public ref class InternalElementType : public SystemUnitClassType
```

**J#**<br />
``` J#
public class InternalElementType extends SystemUnitClassType
```

The InternalElementType type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType__ctor">InternalElementType</a></td><td>
Initializes a new instance of the <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a> class.</td></tr></table>&nbsp;
<a href="#internalelementtype-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Copyright">Copyright</a></td><td>
Get the CopyrightType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Description">Description</a></td><td>
Get the description of this object. The returned object is null when no description element is found!
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitClassType_FrameAttribute">FrameAttribute</a></td><td>
Get and set the Frame attribute
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_InternalElementType_IsFacet">IsFacet</a></td><td>
Gets a value indicating whether this instance is a Facet-Object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_InternalElementType_IsGroup">IsGroup</a></td><td>
Gets a value indicating whether this instance is a Group-Object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_InternalElementType_IsMirror">IsMirror</a></td><td>
Gets a value indicating whether this instance is a Mirror-Object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_InternalElementType_IsPort">IsPort</a></td><td>
Gets a value indicating whether this instance is a Port-Object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Node</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitClassType_RefURIAttribute">RefURIAttribute</a></td><td>
Gets and sets the GeometryReference defined for this object.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_InternalElementType_StaticInfo">StaticInfo</a></td><td>
Gets the static information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Version">Version</a></td><td>
Get the VersionType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr></table>&nbsp;
<a href="#internalelementtype-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Ancestors">Ancestors</a></td><td>
Returns all SystemUnit Classes which are ancestors of this. This SystemUnit Class is included in the enumeration as the first Element, The farthest is the last Element in the enumeration.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Append_InternalElement">Append_InternalElement</a></td><td>
Inserts the internal element after the defined Predecessor. If the Predecessor is null, the InternalElement is inserted at the first position of any other InternalElements
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_AssignNewGUIDs">AssignNewGUIDs</a></td><td>
Assigns new guids to this InternalElement and all of its child InternalElements</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_AssignNewGUIDsAndRedirectExistingInternalLinks">AssignNewGUIDsAndRedirectExistingInternalLinks</a></td><td> **Obsolete. **
Assigns the new GUIds and redirect existing internal links.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects">AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects</a></td><td>
This Method assigns new GUIds to the SystemUnitClass and its subordinate Children, which have an ID. The References to the old IDs in Mirrors and InternalLinks are redirected to the new ID. If a Reference is not found in any of the subordinate Elements, the Reference will not be changed. This Method shall be called, if a Copy of the SystemUnitClass is done or the SystemUnitClass is Copied for Instantiation. When the Class is instantiated, other subordinate Child-SystemUnitClasses should be omitted from the Redirection. This is the default behavior, indicated with the Parameter 'includeSystemUnitClasses'.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Attributes">Attributes</a></td><td>
Enumeration Method for direct Children of Type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CAEXPath">CAEXPath</a></td><td>
Get the path to this in the object tree. For all objects, it returns the XML full Node Path except for Interface instances, then it returns GUID:InterfaceName.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children">Children(Type)</a></td><td>
Gets all Children of this instance which are of the specified childrenType. This returns only the direct Children.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children_1">Children(Type, Func(XmlNode, CAEXBasicObject))</a></td><td>
Gets all Children of this instance which are of the specified childrenType. This returns only the direct Children.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children__1">Children(T)()</a></td><td>
Gets all Children of this instance which are of Type T. This returns only the direct Children.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Children__1_1">Children(T)(Func(XmlNode, T))</a></td><td>
Gets all Children of this instance which are of Type T. This returns only the direct Children.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_clone">clone</a></td><td>
Create a clone of this object via reflection. The underlying XMLNode is normally cloned and a new instance of this class is created via Activator.CreateInstance with the cloned xml node. If an object of type InternalElement should be cloned, the method create_unique copy is called instead of using reflection to automatically get new GUIDs assigned.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CloneNode">CloneNode(Boolean)</a></td><td>
Clones the node.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CloneNode_1">CloneNode(Boolean, Boolean)</a></td><td>
Clones the node.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_ConsistencyCheck_ClassReference">ConsistencyCheck_ClassReference</a></td><td>
Check if the given classPath is a valid path to an existent class in the AML file.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CountElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_Create_UniqueCopy">Create_UniqueCopy()</a></td><td>
Creates a copy of this InternalElement with a new GUID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_Create_UniqueCopy_1">Create_UniqueCopy(Boolean)</a></td><td>
Creates a copy with a unique ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_CreateSystemUnitClass">CreateSystemUnitClass</a></td><td>
Creates a SystemUnitClass from an InternalElement. Some Elements, which may exist in the InternalElement and can't exist in a SystemUnitClass will not be imported to the new SystemUnitClass, these are the RoleRequirements, a RefBaseSystemUnitPath Attribute and all Mapping Objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants(Type)</a></td><td>
Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants_1">Descendants(Type, Func(XmlNode, CAEXBasicObject))</a></td><td>
Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1">Descendants(T)()</a></td><td>
Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1_1">Descendants(T)(Func(XmlNode, T))</a></td><td>
Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Equals">Equals</a></td><td>
Determines, if the specified Object and the current Object are equal.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_ExternalInterfaces">ExternalInterfaces</a></td><td>
Enumeration Method for direct Children of Type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_findExternalInterface">findExternalInterface</a></td><td>
Searches for an ExternalInterface in this InternalElement
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_findInternalElement">findInternalElement</a></td><td>
Resolve a reference to an InternalElement and return the referenced element if found. Use FindFastByID for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_FirstAncestor__1">FirstAncestor(T)</a></td><td>
Gets the first ancestor of the specified type for this CaexObject
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetAttribute(MemberInfo)</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_GetAttribute">GetAttribute(String)</a></td><td>
Gets the attribute with the specified name.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_getAttributeField">getAttributeField</a></td><td>
Get the whole attribute field containing a collection of all attributes of this object.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_GetDerivedAttributes">GetDerivedAttributes</a></td><td>
Obtain a list of attributes that are derived from base classes. The List will also contain the elements own attributes.
 (Overrides <a href="M_CAEX_ClassModel_SystemUnitClassType_GetDerivedAttributes">SystemUnitClassType.GetDerivedAttributes(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_GetDerivedInterfaces">GetDerivedInterfaces</a></td><td>
Obtain a list of interfaces that are derived from base classes. The List will also contain the elements own attributes.
 (Overrides <a href="M_CAEX_ClassModel_SystemUnitClassType_GetDerivedInterfaces">SystemUnitClassType.GetDerivedInterfaces(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementFirst</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementLast</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_GetExternalInterfaces">GetExternalInterfaces</a></td><td>
Gets the external interfaces.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getFullNodePath">getFullNodePath</a></td><td>
Getting the full path from document root to the specified XmlNode. As name of an XmlNode is the value of the contained attribute "name" taken. Hierarchies are separated via the path separator (slash '/'). The name of the document root element CAEXFile is not contained in the path.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getLastAttributeNode">getLastAttributeNode</a></td><td> **Obsolete. **
Gets the last attribute node.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getLastHeaderNode">getLastHeaderNode</a></td><td>
This methods returns the last XmlNode of this CAEX basic object according to the element order given by the CAEX schema. In this context "last" describes the element that is at the end of this header elements.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_getLinkedObjects">getLinkedObjects</a></td><td>
Getting a List of LinkedObjects object of this SystemUnitClass containing references to the concrete referenced InternalElements via an InternalLink.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetParent">GetParent</a></td><td>
This method returns the parent CAEXBasicObject of the current CAEXBasicObject.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedClass">getReferencedClass</a></td><td>
Getting the XmlNode for a class path. Use FindFastByPath for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedGUID">getReferencedGUID</a></td><td>
Parsing a string of form GUID:Interface and returning the GUID
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedInterfaceClass">getReferencedInterfaceClass</a></td><td>
Getting a referenced InterfaceClass. Use FindFastByPath for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedInterfaceName">getReferencedInterfaceName</a></td><td>
Getting the name of the referenced Interface. Use FindFastByPath for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedRoleClass">getReferencedRoleClass</a></td><td>
Getting a referenced RoleClass. Use FindFastByPath for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedSystemUnitClass">getReferencedSystemUnitClass</a></td><td>
Getting a referenced SystemUnitClass. Use FindFastByPath for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetReferenceHierarchy__1">GetReferenceHierarchy(T)</a></td><td>
Getting the reference hierarchy. hierarchy is build up as a queue. the most specialized class is first one in queue
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_Attribute">Insert_Attribute</a></td><td>
Inserting an attribute element to this class
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_Insert_Element">Insert_Element</a></td><td>
Inserting an element of base type TypeBase to this object. The Element is inserted at the first Element of any existing Elements of the same Type if nothing else is explicit defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_ExternalInterface">Insert_ExternalInterface</a></td><td>
Inserting an ExternalInterface to this class. The Element is inserted at the first Element of any existing ExternalInterfaces if nothing else is explicit defined
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_InternalElement">Insert_InternalElement</a></td><td>
Adding an InternalElement to this object. Remark: When inserting the same object at different positions, it is only inserted at the last desired position. If you want to insert the same element more than once, you have to create a clone copy of the object.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_InternalLink">Insert_InternalLink</a></td><td>
Inserts the specified InternalLink as the first InternalLink if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_Insert_MappingObject">Insert_MappingObject</a></td><td>
Adding a MappingObject element to this InternalElement. It is only allowed to add one MappingObject node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_Insert_NewInstance">Insert_NewInstance</a></td><td>
Inserting a new class instance to this object at the First Position of any other Element with the same Type if nothing else is explicit defined.
 (Overrides <a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_NewInstance">SystemUnitClassType.Insert_NewInstance(TypeBase, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_Insert_RoleRequirements">Insert_RoleRequirements</a></td><td>
Inserting a RoleRequirement to this InternalElement. An exception is thrown if a RoleRequirements is already existent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_SupportedRoleClass">Insert_SupportedRoleClass</a></td><td>
Inserts the SupportedRoleClass as the first SupportedRoleClass if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Insert_TypeBaseElement">Insert_TypeBaseElement</a></td><td>
Generic method to insert an element of type TypeBase in this object. This method could be declared as abstract, but then all inherited classes have to implement this method but not all inherited classes use this method.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_InternalElementChildren">InternalElementChildren</a></td><td>
Enumeration Method for direct Children of Type InternalElementType
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_IsPartOfCombinedKinematik">IsPartOfCombinedKinematik</a></td><td> **Obsolete. **
Check if this InternalElement is part of a combined kinematic.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_LinkedObjects">LinkedObjects</a></td><td>
Getting an Enumerable of LinkedObjects object of this SystemUnitClass containing references to the concrete referenced InternalElements via an InternalLink.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_MergeContent">MergeContent</a></td><td>
Merging an InternalElement with the elements of another InternalElement. Header elements are not merged! As Attribute Names are unique, they are not duplicated but the according attribute from contentToMergeWith InternalElement is used to override this one.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_AdditionalInformation">New_AdditionalInformation</a></td><td>
Adding a new AdditionalInformation node to this basic object. It is allowed to insert more than one AdditionalInformation node
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_Attribute">New_Attribute</a></td><td>
A new attribute is added to this object
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Copyright">New_Copyright</a></td><td>
Adding an new Copyright node to this object. If a Copyright node is already existent when calling this method an exception is thrown.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Description">New_Description</a></td><td>
Creating a new description element. An exception is thrown when a description element is already present.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_ExternalInterface">New_ExternalInterface</a></td><td>
Adding a new ExternalInterface instance to this object. The New External Interface is inserted as the first ExternalInterface of any existing Interfaces if nothing else is explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_FrameAttribute">New_FrameAttribute</a></td><td>
Creates a new frame attribute for this object. Position information is internally stored in more than one CAEX attribute.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_InternalElement">New_InternalElement</a></td><td>
Adding a new InternalElement to this object. If not explicit defined, the InternalElement is added as first InternalElement.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_InternalLink">New_InternalLink</a></td><td>
Inserts a new InternalLink as the first InternalLink if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_New_MappingObject">New_MappingObject</a></td><td>
Adding a new MappingObject element to this InternalElement. It is only allowed to add one RoleRequirements node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Revision">New_Revision</a></td><td>
Creating a new revision element. According to CAEX schema each revision element must contain at least the two sub elements "RevisionDate" and "AuthorName". They are created with this revision object. The sibling order according to the CAEX Schema is preserved in that way, that revision nodes are always inserted nodes of type VersionType
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_New_RoleRequirements">New_RoleRequirements()</a></td><td>
Adding a new RoleRequirements element to this InternalElement. It is only allowed to add one RoleRequirements node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_New_RoleRequirements_1">New_RoleRequirements(String)</a></td><td>
New_s the role requirements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_SupportedRoleClass">New_SupportedRoleClass</a></td><td>
Inserts a new SupportedRoleClass as the first SupportedRoleClass if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Version">New_Version</a></td><td>
Creating a new version element. An exception is thrown when a version element is already present. The sibling order according to the CAEX Schema is preserved in that way, that version nodes are always inserted after nodes of type DescriptionType
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_RemoveHeader">RemoveHeader</a></td><td>
Removing all header elements from this basic object
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_ResolveExternalInterfaceReferences">ResolveExternalInterfaceReferences</a></td><td>
Creating an instance of contained externalInterfaces that have a reference to a base class. There is no need to recursive call this method, because interface are not allowed to contain sub-interfaces ToDO Changed with CAEX3.0</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_ResolveInternalElementReferences">ResolveInternalElementReferences</a></td><td>
Resolving all class references of sub-InternalElements of a this InternalElement and replacing them with instances of referenced classes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_InternalElementType_ResolveRoleReferences">ResolveRoleReferences</a></td><td>
Resolving references to RoleClasses and replacing that reference with an instance of the referenced role class. For an internalElement it is only allowed to contain one role reference due to schema.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXObject_SetDescription">SetDescription</a></td><td>
This method sets a description. If no description exists, it is created.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXObject_ToString">ToString</a></td><td>
Returning the name attribute of this element as string representation of the object
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr></table>&nbsp;
<a href="#internalelementtype-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_AdditionalInformation">AdditionalInformation</a></td><td>
The additional information
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitClassType_Attribute">Attribute</a></td><td>
The attribute
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_ChangeMode">ChangeMode</a></td><td>
The change mode
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitClassType_ExternalInterface">ExternalInterface</a></td><td>
The external interface
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXObject_ID">ID</a></td><td>
The identifier
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitClassType_InternalElement">InternalElement</a></td><td>
The internal element
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitClassType_InternalLink">InternalLink</a></td><td>
The internal link
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_InternalElementType_MappingObject">MappingObject</a></td><td>
The mapping object</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXObject_Name">Name</a></td><td>
The name
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_InternalElementType_RefBaseSystemUnitPath">RefBaseSystemUnitPath</a></td><td>
The reference base system unit path</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_Revision">Revision</a></td><td>
The revision
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_InternalElementType_RoleRequirements">RoleRequirements</a></td><td>
The role requirements</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitClassType_SupportedRoleClass">SupportedRoleClass</a></td><td>
The supported role class
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr></table>&nbsp;
<a href="#internalelementtype-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_AddDocumentElement">AddDocumentElement</a></td><td>
Adds a document element to the defined internalElement. A Document Element is semanticaly described with an attached role defined withe the base role class <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> or a derived role class. If no roleclass path is given as a parameter the default is used. If the specified role class path can not be identified as a dreived role from the <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> no document element is added (returns null).
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_AddDocumentElementRole">AddDocumentElementRole</a></td><td>
Add a role reference to a external data role class or derived roleclass defined with the given roleclass path as a supported role class to the internal element. If the specified role class path can not be identified as a dreived role from the <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> no role reference is added (returns false).
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_AddDocumentReference">AddDocumentReference</a></td><td>
Adds a document with the specified external reference interface to the document element. If the given internal element is not a document element or the defined class path to the external reference interface is not derived from the standard base class no interface is added.
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddInstance">AddInstance</a></td><td>
Inserts a new class instance to the parentInternalElement. If there are existing instances of the same Type, the Element is inserted after the last Element of that Type. Before Insertion, the Uniqueness of the Name among the siblings of that Type is checked.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_AddLanguage">AddLanguage</a></td><td>
Adds a language attribute to the internal element. If this is the first language attribute, a simple attribute is added. If this is not the first, a language attribute list is used. A former created simple attribute is transfered to a list item.
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddNewInternalElement_1">AddNewInternalElement</a></td><td>
Creates a new InternalElement and inserts it after the last InternalElement of the parent if the elementName is unique among the childs. The ChangeMode is set to the Value 'Create'
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_AssignedParentAttributes">AssignedParentAttributes</a></td><td>
Get the original parent attributes which are already assigned with the facet
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_AssignedParentInterfaces">AssignedParentInterfaces</a></td><td>
Get the original parent interfaces which are already assigned with the facet
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_AttributesEquals">AttributesEquals</a></td><td>
Compare all Attributes of two Objects with Attributes
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_CaexEquals">CaexEquals</a></td><td>
Compare the CAEXPath of two CaexBasicObjects.
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Clone_Save__1">Clone_Save(T)</a></td><td>
Clones a CAEX Object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom_1">CopyAttributesFrom(InternalElementType, Boolean)</a></td><td>Overloaded.  
copies all attribute of a given InternalElement to the calling InternalElement including childs to another object
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom_3">CopyAttributesFrom(SystemUnitClassType, Boolean)</a></td><td>Overloaded.  
copies all attribute including nested attributes of a given SystemUnitClass to the calling SystemUnitClass to another object
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyDataFromInternalElement">CopyDataFromInternalElement</a></td><td>
This function copies all attributes, the role class reference, SUC class reference and description from the sourc InternalElement of a given InternalElement to the calling InternalElement
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard</a></td><td>
Copies the XML node's outer xml text to the clipboard. The Data format string is set to "CAEX".
 (Defined by <a href="T_AMLEngineExtensions_AutomationMLClipboard">AutomationMLClipboard</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_DocumentElements">DocumentElements</a></td><td>
Gets all Internal Element Children from the specified internal element which are document elements.
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByID">FindByID(String)</a></td><td>Overloaded.  
Searches an object starting from the given CAEXBasicObject that has the given ID, the expected type must be casted in the source code. This search bases on XPath and is slow.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByID__1">FindByID(T)(String)</a></td><td>Overloaded.  
Searches an object starting from the given CAEXBasicObject that has the given ID, the expected type must be given in angle brackets.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByXPath">FindByXPath(String)</a></td><td>Overloaded.  
Searches a CAEXBasicObject from the given xPath, you must cast the returned CAEXBasicObject into the type you expect. The search bases on XPath and is slow. For speed optimization, use FindFastByPath instead. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByXPath__1">FindByXPath(T)(String)</a></td><td>Overloaded.  
Searches a CAEXBasicObject from the given xPath, the type must be given in angle brackets. The search bases on XPath and is slow. For speed optimization, use FindFastByPath instead. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindFastByPath_1">FindFastByPath</a></td><td>
Performs a document wide fast search and returns a CAEXObject given by its ID. It is fast due to hash table support. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachExternalInterface">ForEachExternalInterface</a></td><td>
perform an action on each External Interface in the systemunitClass
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachInternalElement">ForEachInternalElement</a></td><td>
perform an action on each InternalElement Child in the systemunitClass
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachRequiredRoleClass">ForEachRequiredRoleClass</a></td><td>
perform an action on each RoleRequirement in the internalElement
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachSupportedRoleClass">ForEachSupportedRoleClass</a></td><td>
perform an action on each supported RoleClass in the systemUnitClass
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllFullRolePathNamesForRequiredRoles">GetAllFullRolePathNamesForRequiredRoles</a></td><td>
Gets all full role path names of the required roles for the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllFullRolePathNamesForSupportedRoles">GetAllFullRolePathNamesForSupportedRoles</a></td><td>
Gets all full role path names of the supported roles for the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElementIDs">GetAllInternalElementIDs</a></td><td>
Returns a list of all internal element IDs from all child internal elements (recursive)
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements_3">GetAllInternalElements</a></td><td>
Returns an Enumerable of all internal elements below a given system Unit Class element (recursive)
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetAllInternalElementsDeep">GetAllInternalElementsDeep</a></td><td>
Gets all Internal Elements of a SystemUnitClass and its SubElements
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalLinks">GetAllInternalLinks</a></td><td>
Get all internal links from an internal element and all child internal elements (recursive)
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAllLibraryClasses">GetAllLibraryClasses</a></td><td>
Get all library classes withing a given Library object or CAEX-Class Object
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAllParentInternalElements">GetAllParentInternalElements</a></td><td>
Gets all parents in correct order from root parent element to obj excluding the element itself.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetAllPropertySetElementsDeep">GetAllPropertySetElementsDeep</a></td><td>
Get all InternalElements of the SystemUnitClass, which are PropertySets, regardless of there nesting level
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllRoleNamesForRequiredRoles">GetAllRoleNamesForRequiredRoles</a></td><td>
Gets all role names of the required roles for the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllRoleNamesForSupportedRoles">GetAllRoleNamesForSupportedRoles</a></td><td>
Gets all role names of the supported roles for the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAncestors__1">GetAncestors(T)</a></td><td>
Gets all Ancestors in the Hierarchy of the specified Caex-Object, which are of Type T
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetChangeMode">GetChangeMode</a></td><td>
Returns the change mode out of the given CAEXBasicObject.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetClassLibrary__1">GetClassLibrary(T)</a></td><td>
Enables every CAEXBasicObject, to get its class Library. You must specify the type of the ClassLibrary-Type that you expect.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetClassName_1">GetClassName</a></td><td>
Returns the class name of the given InternalElement.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetFullClassName_1">GetFullClassName</a></td><td>
Returns the class name of the given InternalElement.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetInternalElementsAndExternalInterfaces">GetInternalElementsAndExternalInterfaces</a></td><td>
Get all internal elements and interfaces of the given CAEXObject as flat list
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_GetLanguages">GetLanguages</a></td><td>
Gets the languages, defined for the document element. If the given internal element is not a document element, the collection is empty.
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetLibraryOfCaexObject">GetLibraryOfCaexObject</a></td><td>
Gets the library of any caex object.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">GetMetaObjectInformation()</a></td><td>Overloaded.  
this methods returns the meta information out of an existing AutomationML file for an AutomationML Object
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation_1">GetMetaObjectInformation(String)</a></td><td>Overloaded.  
this methods returns the meta information out of an existing AutomationML file for an AutomationML Object and a specific Writer-ID
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetParent">GetParent()</a></td><td>Overloaded.  
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must cast the result in your own code.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetParent__1">GetParent(T)()</a></td><td>Overloaded.  
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must specify the type of the CAEX_ClassModel type that you exspect.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetParentNodeName">GetParentNodeName</a></td><td>
Returns the AML node name of the parent
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseClassPath_2">GetRefBaseClassPath</a></td><td>
Get the ClassPath of a SystemUnitClassType (Inheritance Relation)
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseSystemUnitPath">GetRefBaseSystemUnitPath</a></td><td>
Returns the path of the referenced SystemUnitClass with path information, or an empty string if not available.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRoleName">GetRoleName</a></td><td>
Gets the role name of the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasAssignedParentAttributes">HasAssignedParentAttributes</a></td><td>
Tests, if there are parent attributes which are already assigned with the facet.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasAssignedParentInterfaces">HasAssignedParentInterfaces</a></td><td>
Tests, if there are parent interfaces which are already assigned with the facet
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasAttributeOfParent">HasAttributeOfParent</a></td><td>
Determines whether the facet has this attribute of the parent.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasColladaInterface">HasColladaInterface</a></td><td>
Determines whether the specified systemUnitClass has a collada interface.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasInterfaceOfParent">HasInterfaceOfParent</a></td><td>
Determines whether the facet has this interface of the parent.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_HasMappingToSystemUnitAttribute">HasMappingToSystemUnitAttribute</a></td><td>
An InternalElement is searched for a MappingObject, which has an AttributeNameMapping with a SystemUnitAttributeName, which is equal to the name of the input attribute
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasNotAssignedParentAttributes">HasNotAssignedParentAttributes</a></td><td>
Tests, if there are parent attributes which are yet not assigned with the facet.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_HasNotAssignedParentInterfaces">HasNotAssignedParentInterfaces</a></td><td>
Tests, if there are parent interfaces which are yet not assigned with the facet
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasPLCOpenInterface">HasPLCOpenInterface</a></td><td>
Determines whether the specified systemUnitClass has a PLCOpen interface.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference">HasRoleReference(String)</a></td><td>Overloaded.  
Checks, if a role reference is present in the RoleRequirements or the SupportedRoleClasses of the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference_2">HasRoleReference(String)</a></td><td>Overloaded.  
Checks, if a role reference is present in the SupportedRoleClasses of the given systemUnitClass.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference_1">HasRoleReference(RoleClassType)</a></td><td>Overloaded.  
Checks, if a role reference to the RoleClass is present in the SupportedRoleClasses of the given systemUnitClass.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_ExternalInterface">Import_ExternalInterface</a></td><td>
Importing an ExternalInterface from another document context. Unlike method Insert_ExternalInterface(..) ExternalInterfaces that are coming from other files can be inserted.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_InternalElement_1">Import_InternalElement</a></td><td>
Importing an InternalElement from another document context. Unlike method Insert_InternalElement(..) InternalElements that are coming from other files can be inserted.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_InternalElementDirectlyMappsToSystemUnitClass">InternalElementDirectlyMappsToSystemUnitClass</a></td><td>
Test, if an InternalElements RoleRequirement ist directly supported from any SupportedRole of the SystemUnitClass
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_InternalElementEquals">InternalElementEquals</a></td><td>
Compare the the Attribute- and Interface-Definitions of two InternalElement Objects
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_InternalElementMappsToSystemUnitClassWithAncestorRole">InternalElementMappsToSystemUnitClassWithAncestorRole</a></td><td>
Test, if an InternalElements RoleRequirement is supported from any SupportedRole of the SystemUnitClass and the SupportedRole is an Ancestor of the Required Role. The returned result is the Ancestor Generation of the Supported Role (-1=no Ancestor, 0=Identical, 1=Parent, 2=GrandParent, ...)
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_IsDocumentElement">IsDocumentElement</a></td><td>
Determines whether the specified internal element is a document element.
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_IsPropertySetElement">IsPropertySetElement</a></td><td>
An InternalElement is checked, whether its required role is derived from the AutomationML PropertySet RoleClass. This RoleClass is identified via its Path which should be <a href="F_AMLEngineExtensions_MappingExtension_AutomationMLPropertySetRoleClassReference">AutomationMLPropertySetRoleClassReference</a>
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Name">Name</a></td><td>
Get the Name of the specified object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_SpecificExtensions_New_Revision">New_Revision</a></td><td>
Creates a new Revision object including dataTime and AuthorName
 (Defined by <a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_NotAssignedParentAttributes">NotAssignedParentAttributes</a></td><td>
Get the parent attributes which are yet not assigned with the facet
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_NotAssignedParentInterfaces">NotAssignedParentInterfaces</a></td><td>
Get the parent interfaces which are yet not assigned with the facet
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_OwnerDocument">OwnerDocument</a></td><td>
returns a CAEXDocument of an XML node
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_PropertySetAttributeMapping">PropertySetAttributeMapping</a></td><td>
This Extension Methods performs a search on the systemUnitClass and its elements for any InternalElement with an assigned PropertySet and an assigned MappingObject and AttributeNameMapping, which has a SystemUnitAttributeName, which maps to the Name of the input attribute. It returns the InternalElement Object, if it is found, otherwise the result is null
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Remove">Remove</a></td><td>
Deletes the object from the AML document.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_RemoveSplitPoint">RemoveSplitPoint</a></td><td>
Remove a split point defined for this object.
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_RemoveSubElements__1">RemoveSubElements(T)</a></td><td>
Removes all InternalElement and ExternalInterface Elements from a SystemUnit Class.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Replace__1">Replace(T)</a></td><td>
Replaces a CaexObject by another CaexObject
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_RoleReference">RoleReference</a></td><td>
returns the role reference if it is present in the RoleRequirements or the SupportedRoleClasses of the given internal element.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetChangeMode">SetChangeMode</a></td><td>
Sets or removes the change mode of the given CAEXBasicObject.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">SetMetaObjectInformation(MetaObjectInformation)</a></td><td>Overloaded.  
this method is a short version of the setMetaInformation for any caex object
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation_1">SetMetaObjectInformation(String, String, String)</a></td><td>Overloaded.  
this function sets the meta information to store tool specific object-IDs
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetRole">SetRole</a></td><td>
Sets the role class path of the provided InternalElement.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint_2">SetSplitPoint</a></td><td>
Record a split point for this object. Will be split off and written to file only by SaveSplitModelParts().
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPointIfPossible">SetSplitPointIfPossible</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr></table>&nbsp;
<a href="#internalelementtype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />