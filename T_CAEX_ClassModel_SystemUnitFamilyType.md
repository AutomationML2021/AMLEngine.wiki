# SystemUnitFamilyType Class
 

Class SystemUnitFamilyType.

Class SystemUnitFamilyType.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;TypeBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.SystemUnitFamilyType<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class SystemUnitFamilyType : SystemUnitClassType, 
	IInstantiable, IClassWithBaseClassReference, IObjectWithAttributes
```

**VB**<br />
``` VB
Public Class SystemUnitFamilyType
	Inherits SystemUnitClassType
	Implements IInstantiable, IClassWithBaseClassReference, IObjectWithAttributes
```

**C++**<br />
``` C++
public ref class SystemUnitFamilyType : public SystemUnitClassType, 
	IInstantiable, IClassWithBaseClassReference, IObjectWithAttributes
```

**J#**<br />
``` J#
public class SystemUnitFamilyType extends SystemUnitClassType implements IInstantiable, 
	IClassWithBaseClassReference, IObjectWithAttributes
```

The SystemUnitFamilyType type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType__ctor">SystemUnitFamilyType</a></td><td>
Initializes a new instance of the SystemUnitFamilyType class.</td></tr></table>&nbsp;
<a href="#systemunitfamilytype-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_BaseClass">BaseClass</a></td><td>
Gets or sets the base class for this instance. if another base class is set, the value is overwritten.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_ClassName">ClassName</a></td><td>
Gets the name of the CAEXObject.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Copyright">Copyright</a></td><td>
Get the CopyrightType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Description">Description</a></td><td>
Get the description of this object. The returned object is null when no description element is found!
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitClassType_FrameAttribute">FrameAttribute</a></td><td>
Get and set the Frame attribute
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_GetRefBaseClassPath">GetRefBaseClassPath</a></td><td>
Gets the reference base class path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_IDValue">IDValue</a></td><td>
Gets the identifier value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Node</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_ReferencedClassName">ReferencedClassName</a></td><td>
Gets the name of the referenced base class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_ReferencedClassPath">ReferencedClassPath</a></td><td>
Gets the full path of the referenced base class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitClassType_RefURIAttribute">RefURIAttribute</a></td><td>
Gets and sets the GeometryReference defined for this object.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_SetRefBaseClassPath">SetRefBaseClassPath</a></td><td>
Sets the reference base class path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_SystemUnitFamilyType_StaticInfo">StaticInfo</a></td><td>
Gets the static information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Version">Version</a></td><td>
Get the VersionType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr></table>&nbsp;
<a href="#systemunitfamilytype-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Ancestors">Ancestors</a></td><td>
Returns all SystemUnit Classes which are ancestors of this. This SystemUnit Class is included in the enumeration as the first Element, The farthest is the last Element in the enumeration.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Append_InternalElement">Append_InternalElement</a></td><td>
Inserts the internal element after the defined Predecessor. If the Predecessor is null, the InternalElement is inserted at the first position of any other InternalElements
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_AssignNewGUIDsAndRedirectExistingInternalLinks">AssignNewGUIDsAndRedirectExistingInternalLinks</a></td><td> **Obsolete. **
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
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CountElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_CreateClassInstance">CreateClassInstance</a></td><td>
Creates an instance of this class and returns the instance as a new InternalElement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants(Type)</a></td><td>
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
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_GetAttribute">GetAttribute(String)</a></td><td>
Gets the attribute with the specified name.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetAttribute(MemberInfo)</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_getAttributeField">getAttributeField</a></td><td>
Get the whole attribute field containing a collection of all attributes of this object.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_getClassForPath">getClassForPath</a></td><td> **Obsolete. **
Getting the class for a given path. The path value is evaluated via an XPath search through the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_GetDerivedAttributes">GetDerivedAttributes</a></td><td>
Obtain a list of attributes that are derived from base classes. The List will also contain the elements own attributes.
 (Overrides <a href="M_CAEX_ClassModel_SystemUnitClassType_GetDerivedAttributes">SystemUnitClassType.GetDerivedAttributes(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_GetDerivedInterfaces">GetDerivedInterfaces</a></td><td>
Gets the derived interfaces, which include the
 (Overrides <a href="M_CAEX_ClassModel_SystemUnitClassType_GetDerivedInterfaces">SystemUnitClassType.GetDerivedInterfaces(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_GetDerivedSupportedRoles">GetDerivedSupportedRoles</a></td><td>
Gets the derived supported Roles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementFirst</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementLast</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_GetExternalInterfaces">GetExternalInterfaces</a></td><td>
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
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_getReferencedClass">getReferencedClass</a></td><td>
Gets the referenced class.
 (Overrides <a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedClass">CAEXBasicObject.getReferencedClass(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getReferencedGUID">getReferencedGUID</a></td><td>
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
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_Insert_Element">Insert_Element</a></td><td>
Inserting an element generically to this object. If nothing else is explicit defined, the Element is inserted as the first of it's kind.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_ExternalInterface">Insert_ExternalInterface</a></td><td>
Inserting an ExternalInterface to this class. The Element is inserted at the first Element of any existing ExternalInterfaces if nothing else is explicit defined
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_InternalElement">Insert_InternalElement</a></td><td>
Adding an InternalElement to this object. Remark: When inserting the same object at different positions, it is only inserted at the last desired position. If you want to insert the same element more than once, you have to create a clone copy of the object.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_InternalLink">Insert_InternalLink</a></td><td>
Inserts the specified InternalLink as the first InternalLink if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_NewInstance">Insert_NewInstance</a></td><td>
Inserting a new class instance to this object. This method can be overridden in derived classes. The Instance is inserted as the first instance of any other element with the same type if nothing else is explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_Insert_SupportedRoleClass">Insert_SupportedRoleClass</a></td><td>
Inserts the SupportedRoleClass as the first SupportedRoleClass if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_Insert_SystemUnitFamilyType">Insert_SystemUnitFamilyType</a></td><td>
Appending a SystemUnitFamilyType object into this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Insert_TypeBaseElement">Insert_TypeBaseElement</a></td><td>
Generic method to insert an element of type TypeBase in this object. This method could be declared as abstract, but then all inherited classes have to implement this method but not all inherited classes use this method.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_InternalElementChildren">InternalElementChildren</a></td><td>
Enumeration Method for direct Children of Type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_LinkedObjects">LinkedObjects</a></td><td>
Getting an Enumerable of LinkedObjects object of this SystemUnitClass containing references to the concrete referenced InternalElements via an InternalLink.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_MergeClasses">MergeClasses</a></td><td>
Merging a class with the elements of its referenced base class. Header elements are not merged!</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_AdditionalInformation">New_AdditionalInformation</a></td><td>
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
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Revision">New_Revision</a></td><td>
Creating a new revision element. According to CAEX schema each revision element must contain at least the two sub elements "RevisionDate" and "AuthorName". They are created with this revision object. The sibling order according to the CAEX Schema is preserved in that way, that revision nodes are always inserted nodes of type VersionType
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitClassType_New_SupportedRoleClass">New_SupportedRoleClass</a></td><td>
Inserts a new SupportedRoleClass as the first SupportedRoleClass if nothing else if explicit defined.
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_New_SystemUnitClass">New_SystemUnitClass</a></td><td>
Adding a new SystemUnitClass to this SystemUnitClass</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Version">New_Version</a></td><td>
Creating a new version element. An exception is thrown when a version element is already present. The sibling order according to the CAEX Schema is preserved in that way, that version nodes are always inserted after nodes of type DescriptionType
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_RemoveHeader">RemoveHeader</a></td><td>
Removing all header elements from this basic object
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXObject_SetDescription">SetDescription</a></td><td>
This method sets a description. If no description exists, it is created.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_SystemUnitClassChildren">SystemUnitClassChildren</a></td><td>
Gets all Children SystemUnitFamilyType Objects of this SystemUnitClass.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SystemUnitFamilyType_SystemUnitClassDescendants">SystemUnitClassDescendants</a></td><td>
Gets all descendant SystemUnitFamilyType Objects of this SystemUnitClass. SystemUnitClasses on all levels below this SystemUnitClass are returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXObject_ToString">ToString</a></td><td>
Returning the name attribute of this element as string representation of the object
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr></table>&nbsp;
<a href="#systemunitfamilytype-class">Back to Top</a>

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
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXObject_Name">Name</a></td><td>
The name
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitFamilyType_RefBaseClassPath">RefBaseClassPath</a></td><td>
The reference base class path</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_Revision">Revision</a></td><td>
The revision
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitClassType_SupportedRoleClass">SupportedRoleClass</a></td><td>
The supported role class
 (Inherited from <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_SystemUnitFamilyType_SystemUnitClass">SystemUnitClass</a></td><td>
The system unit class</td></tr></table>&nbsp;
<a href="#systemunitfamilytype-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_AddDocumentElement">AddDocumentElement</a></td><td>
Adds a document element to the defined internalElement. A Document Element is semanticaly described with an attached role defined withe the base role class <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> or a derived role class. If no roleclass path is given as a parameter the default is used. If the specified role class path can not be identified as a dreived role from the <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> no document element is added (returns null).
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddNewInternalElement_1">AddNewInternalElement</a></td><td>
Creates a new InternalElement and inserts it after the last InternalElement of the parent if the elementName is unique among the childs. The ChangeMode is set to the Value 'Create'
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_All">All</a></td><td>
Returns a flat list of all attributes of an object, nested attributes inclusive.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_AttributesEquals">AttributesEquals</a></td><td>
Compare all Attributes of two Objects with Attributes
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_CaexEquals">CaexEquals</a></td><td>
Compare the CAEXPath of two CaexBasicObjects.
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom_2">ClassIsDerivedFrom(String)</a></td><td>Overloaded.  
Determines, if the specified class is directly or indirectly (across multiple generations) a descendant of the class, which is uniquely identified wird the specified baseClass path. The base class path or the referenced class path may contain alias identifiers. If alias identifiers are present, the method tries to load the externaly referenced document. If a referenced document is loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path
 (Defined by <a href="T_AMLEngineExtensions_ExternalReferenceDocumentExtensions">ExternalReferenceDocumentExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom_1">ClassIsDerivedFrom(CAEXObject)</a></td><td>Overloaded.  
Determines, if the specified class is directly or indirectly (across multiple generations) a descendant of the specified base class. This method can be used, if the classes are distributed over different caex documents, the documents should be referenced by external references and alias references. If a referenced document needs to be loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path.
 (Defined by <a href="T_AMLEngineExtensions_ExternalReferenceDocumentExtensions">ExternalReferenceDocumentExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Clone_Save__1">Clone_Save(T)</a></td><td>
Clones a CAEX Object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom_3">CopyAttributesFrom</a></td><td>
copies all attribute including nested attributes of a given SystemUnitClass to the calling SystemUnitClass to another object
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard</a></td><td>
Copies the XML node's outer xml text to the clipboard. The Data format string is set to "CAEX".
 (Defined by <a href="T_AMLEngineExtensions_AutomationMLClipboard">AutomationMLClipboard</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_CreateListAttribute">CreateListAttribute</a></td><td>
Creates a new list attribute for an element which can have attributes.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ExternalDataReference_ExternalDataReference_DocumentElements">DocumentElements</a></td><td>
Gets all Internal Element Children from the specified internal element which are document elements.
 (Defined by <a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_FindAttributeWithPath">FindAttributeWithPath</a></td><td>
Tries to find an attribute among the attributes of the specified objectWithAttributes which is uniquely identified with the specified attribute path. The attribute path should be a concatenation of names of nested attributes - don't use the full node path to locate an attribute with this method <a href="P_CAEX_ClassModel_AttributeType_AttributePath">AttributePath</a>.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_FindByID">FindByID(String)</a></td><td>Overloaded.  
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
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachSupportedRoleClass">ForEachSupportedRoleClass</a></td><td>
perform an action on each supported RoleClass in the systemUnitClass
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ActionExtensions_ForEachSystemUnitClass">ForEachSystemUnitClass</a></td><td>
perform an action on each SystemUnitClass - Child in the systemUnitClass
 (Defined by <a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElementIDs">GetAllInternalElementIDs</a></td><td>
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
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAncestors__1">GetAncestors(T)</a></td><td>
Gets all Ancestors in the Hierarchy of the specified Caex-Object, which are of Type T
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttribute">GetAttribute(String)</a></td><td>Overloaded.  
Finds an attribute with a given name.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_GetAttribute">GetAttribute(String)</a></td><td>Overloaded.  
Gets the attribute with the specified name.
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttributeValue">GetAttributeValue</a></td><td>
Returns an attribute value of a given attribute name.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetChangeMode">GetChangeMode</a></td><td>
Returns the change mode out of the given CAEXBasicObject.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetClassLibrary__1">GetClassLibrary(T)</a></td><td>
Enables every CAEXBasicObject, to get its class Library. You must specify the type of the ClassLibrary-Type that you expect.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetInternalElementsAndExternalInterfaces">GetInternalElementsAndExternalInterfaces</a></td><td>
Get all internal elements and interfaces of the given CAEXObject as flat list
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetLibraryOfCaexObject">GetLibraryOfCaexObject</a></td><td>
Gets the library of any caex object.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">GetMetaObjectInformation()</a></td><td>Overloaded.  
this methods returns the meta information out of an existing AutomationML file for an AutomationML Object
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation_1">GetMetaObjectInformation(String)</a></td><td>Overloaded.  
this methods returns the meta information out of an existing AutomationML file for an AutomationML Object and a specific Writer-ID
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetOwnAndDerivedAttributes">GetOwnAndDerivedAttributes</a></td><td>
Get all Attributes of the CAEXObjects, including all own and derived attributes
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetParent">GetParent()</a></td><td>Overloaded.  
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must cast the result in your own code.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetParent__1">GetParent(T)()</a></td><td>Overloaded.  
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must specify the type of the CAEX_ClassModel type that you exspect.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetParentNodeName">GetParentNodeName</a></td><td>
Returns the AML node name of the parent
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseClassPath_2">GetRefBaseClassPath</a></td><td>
Get the ClassPath of a SystemUnitClassType (Inheritance Relation)
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasColladaInterface">HasColladaInterface</a></td><td>
Determines whether the specified systemUnitClass has a collada interface.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasPLCOpenInterface">HasPLCOpenInterface</a></td><td>
Determines whether the specified systemUnitClass has a PLCOpen interface.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference_2">HasRoleReference(String)</a></td><td>Overloaded.  
Checks, if a role reference is present in the SupportedRoleClasses of the given systemUnitClass.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference_1">HasRoleReference(RoleClassType)</a></td><td>Overloaded.  
Checks, if a role reference to the RoleClass is present in the SupportedRoleClasses of the given systemUnitClass.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Name">Name</a></td><td>
Get the Name of the specified object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_SpecificExtensions_New_Revision">New_Revision</a></td><td>
Creates a new Revision object including dataTime and AuthorName
 (Defined by <a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_OwnerDocument">OwnerDocument</a></td><td>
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
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_2">SetAttributeValue(String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist) as child of the parent object parameter.
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue">SetAttributeValue(String, Double)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist) as child of the parent object parameter. Sets the AttributeDataType to xs:double
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_3">SetAttributeValue(String, String, String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist).
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_1">SetAttributeValue(String, Double, Double, String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist). Sets the AttributeDataType to xs:double
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_4">SetAttributeValue(String, String, String, String, String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist).
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetChangeMode">SetChangeMode</a></td><td>
Sets or removes the change mode of the given CAEXBasicObject.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">SetMetaObjectInformation(MetaObjectInformation)</a></td><td>Overloaded.  
this method is a short version of the setMetaInformation for any caex object
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation_1">SetMetaObjectInformation(String, String, String)</a></td><td>Overloaded.  
this function sets the meta information to store tool specific object-IDs
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPointIfPossible">SetSplitPointIfPossible</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr></table>&nbsp;
<a href="#systemunitfamilytype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />