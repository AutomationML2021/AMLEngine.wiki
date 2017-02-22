# AttributeType Class
 

Class AttributeType.

Class AttributeType.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;TypeBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.AttributeType<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_FrameAttributeType">CAEX_ClassModel.FrameAttributeType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_RefTypeAttributeType">CAEX_ClassModel.RefTypeAttributeType</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CAEX_ClassModel_RefURIAttributeType">CAEX_ClassModel.RefURIAttributeType</a><br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class AttributeType : CAEXObject, 
	IObjectWithAttributes
```

**VB**<br />
``` VB
Public Class AttributeType
	Inherits CAEXObject
	Implements IObjectWithAttributes
```

**C++**<br />
``` C++
public ref class AttributeType : public CAEXObject, 
	IObjectWithAttributes
```

**J#**<br />
``` J#
public class AttributeType extends CAEXObject implements IObjectWithAttributes
```

The AttributeType type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType__ctor">AttributeType</a></td><td>
Initializes a new instance of the <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a> class.</td></tr></table>&nbsp;
<a href="#attributetype-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_AttributeType_AttributePath">AttributePath</a></td><td>
Gets the Attribute Path. For Nested Attributes the Path is a concatenation of all Attribute names of the ancestor attributes separated with a dot. For Root Attributes, the Path is identical to the Attribute name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Copyright">Copyright</a></td><td>
Get the CopyrightType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_AttributeType_DefaultValue">DefaultValue</a></td><td>
Get and set the DefaultValue of this object. A new DefaultValue object is created when not present.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Description">Description</a></td><td>
Get the description of this object. The returned object is null when no description element is found!
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_AttributeType_FrameAttribute">FrameAttribute</a></td><td>
Get and set the Frame attribute</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Node</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_AttributeType_RefURIAttribute">RefURIAttribute</a></td><td>
Gets and sets the GeometryReference defined for this object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_AttributeType_RootAttribute">RootAttribute</a></td><td>
Gets the root attribute of a sub attribute. If this instance is a sub attribute of a structured attribute, the top level root attribute is returned. If this instance is not a sub attribute, the root attribute is identical to this instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_AttributeType_StaticInfo">StaticInfo</a></td><td>
Gets the static information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_AttributeType_Value">Value</a></td><td>
Field to get and set the value of this attribute. A new Value element is created if not present.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Version">Version</a></td><td>
Get the VersionType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr></table>&nbsp;
<a href="#attributetype-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_CAEXPath">CAEXPath</a></td><td>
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
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AttributeType_ClrToXmlType">ClrToXmlType</a></td><td>
Gets the xmlType type for the specified clr type. The Mapping is done according to <a href="https://msdn.microsoft.com/en-us/library/xa669bew(v=vs.110).aspx" target="_blank">Mapping XML Data Types to CLR Types.</a> This reverse mapping is not unambiguous. If more than one mapping is possible, the most common used description is generated. If No mapping is defined the 'xs:string' is used.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_ConsistencyCheck_ClassReference">ConsistencyCheck_ClassReference</a></td><td>
Check if the given classPath is a valid path to an existent class in the AML file.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CountElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CreateElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants(Type)</a></td><td>
Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants_1">Descendants(Type, Func(XmlNode, CAEXBasicObject))</a></td><td>
Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1">Descendants(T)()</a></td><td>
Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1_1">Descendants(T)(Func(XmlNode, T))</a></td><td>
Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Equals">Equals</a></td><td>
Determines, if the specified Object and the current Object are equal.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_findInternalElement">findInternalElement</a></td><td>
Resolve a reference to an InternalElement and return the referenced element if found. Use FindFastByID for speed optimizations.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_FirstAncestor__1">FirstAncestor(T)</a></td><td>
Gets the first ancestor of the specified type for this CaexObject
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetAttribute(MemberInfo)</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_GetAttribute">GetAttribute(String)</a></td><td>
Gets the attribute with the specified name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_getAttributeField">getAttributeField</a></td><td>
Get the whole attribute field containing a collection of all attributes of this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_GetDateTime">GetDateTime</a></td><td>
Parse the Attribute Value string as dateTime. If the string can not be parsed, a format exception is returned. This method uses the XmlConvert ToDateTime(String, XmlDateTimeSerializationMode) method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_GetDerivedAttributes">GetDerivedAttributes</a></td><td>
An attribute type does not have any class references and therefore no derived attributes. If includeOwn is set to false, the returned list will always be the empty list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_GetDouble">GetDouble</a></td><td>
Parse the Attribute Value string as double. If the string can not be parsed, a format exception is returned. This method uses the XmlConvert ToDouble(String) method and a fallback conversion, if the first conversion fails.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementFirst</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetElementLast</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getFullNodePath">getFullNodePath</a></td><td>
Getting the full path from document root to the specified XmlNode. As name of an XmlNode is the value of the contained attribute "name" taken. Hierarchies are separated via the path separator (slash '/'). The name of the document root element CAEXFile is not contained in the path.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getLastAttributeNode">getLastAttributeNode</a></td><td> **Obsolete. **
Gets the last attribute node.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_getLastHeaderNode">getLastHeaderNode</a></td><td>
This methods returns the last XmlNode of this CAEX basic object according to the element order given by the CAEX schema. In this context "last" describes the element that is at the end of this header elements.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_GetParent">GetParent</a></td><td>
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
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_GetTypedValue">GetTypedValue</a></td><td>
Parse the Attribute Value string with the information, given in the <a href="F_CAEX_ClassModel_AttributeType_AttributeDataType">AttributeDataType</a>. If no Datatype is defined, the value string is returned. If a Datatype is defined, visit <a href="http://docstore.mik.ua/orelly/xml/schema/ch04_01.htm" target="_blank">XML Datatypes</a> for a description of type conversion behavior. As an example, for all DataTypes, which are converted to the .net String Type (xs:string, xs:normalizedString, etc..) whitespace replacement is performed, according to the restrictions defined by the AttributeDataType. For xs:ENTITIES, xs:IDREFS and xs:NMTOKENS the attribute value is converted to a whitespace-separated list of strings with the naming restricton of the base type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_Insert_Attribute">Insert_Attribute</a></td><td>
Appending an attribute element to this class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_Insert_Element">Insert_Element</a></td><td>
Inserting an element generically to this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_Insert_TypeBaseElement">Insert_TypeBaseElement</a></td><td>
Generic method to insert an element of type TypeBase in this object. This method could be declared as abstract, but then all inherited classes have to implement this method but not all inherited classes use this method.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_AdditionalInformation">New_AdditionalInformation</a></td><td>
Adding a new AdditionalInformation node to this basic object. It is allowed to insert more than one AdditionalInformation node
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_Attribute">New_Attribute</a></td><td>
Adding a new attribute child node to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_Constraint">New_Constraint</a></td><td>
Adding a Constraint node to this attribute. Use this method with caution. A constraint node has to be further specified by one of the three types: OrdinalScaledType, NominalScaledType or UnknownType. You can use the appropriate methods New_OrdinalScaledConstraint, New_NominalScaledConstraint or New_UnknownConstraint to add a constraint with the desired type in one step. If you forget to add a type to this constraint you will be no more conform to the schema!</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Copyright">New_Copyright</a></td><td>
Adding an new Copyright node to this object. If a Copyright node is already existent when calling this method an exception is thrown.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_DefaultValue">New_DefaultValue</a></td><td>
A new DefaultValue is added to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Description">New_Description</a></td><td>
Creating a new description element. An exception is thrown when a description element is already present.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_NominalScaledConstraint">New_NominalScaledConstraint</a></td><td>
A new nominal scaled constraint is added to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_OrdinalScaledConstraint">New_OrdinalScaledConstraint</a></td><td>
A new ordinal scaled constraint is added to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_RefSemantic">New_RefSemantic</a></td><td>
Adding a new RefSemantic node to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Revision">New_Revision</a></td><td>
Creating a new revision element. According to CAEX schema each revision element must contain at least the two sub elements "RevisionDate" and "AuthorName". They are created with this revision object. The sibling order according to the CAEX Schema is preserved in that way, that revision nodes are always inserted nodes of type VersionType
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_UnknownConstraint">New_UnknownConstraint</a></td><td>
A new unknown constraint is added to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_New_Value">New_Value</a></td><td>
Add a new Value element to this attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_New_Version">New_Version</a></td><td>
Creating a new version element. An exception is thrown when a version element is already present. The sibling order according to the CAEX Schema is preserved in that way, that version nodes are always inserted after nodes of type DescriptionType
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveAttribute</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElement</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RemoveElementAt</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXBasicObject_RemoveHeader">RemoveHeader</a></td><td>
Removing all header elements from this basic object
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_SetDateTime">SetDateTime</a></td><td>
Sets the specified dateTime value as the attribute value. The AttributeDataType is set to xs:dateTime</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXObject_SetDescription">SetDescription</a></td><td>
This method sets a description. If no description exists, it is created.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_SetDouble">SetDouble</a></td><td>
Sets the specified double value as the attribute value. The AttributeDataType is set to xs:double</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_CAEXObject_ToString">ToString</a></td><td>
Returning the name attribute of this element as string representation of the object
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_TryGetDateTime">TryGetDateTime</a></td><td>
Tries to parse the Attribute Value string as dateTime. This method uses the XmlConvert ToDateTime(String, XmlDateTimeSerializationMode) method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_AttributeType_TryGetDouble">TryGetDouble</a></td><td>
Tries to parse the Attribute Value string as double. This method uses the XmlConvert ToDouble(String) method and a fallback conversion, if the first conversion fails.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_AttributeType_XmlToClrType">XmlToClrType</a></td><td>
Gets the clr type for the specified xmlType. The Mapping is done according to <a href="https://msdn.microsoft.com/en-us/library/xa669bew(v=vs.110).aspx" target="_blank">Mapping XML Data Types to CLR Types</a></td></tr></table>&nbsp;
<a href="#attributetype-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_AdditionalInformation">AdditionalInformation</a></td><td>
The additional information
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_AttributeType_Attribute">Attribute</a></td><td>
The attribute</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_AttributeType_AttributeDataType">AttributeDataType</a></td><td>
The attribute data type</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_ChangeMode">ChangeMode</a></td><td>
The change mode
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_AttributeType_Constraint">Constraint</a></td><td>
The constraint</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_FRAME_NAME">FRAME_NAME</a></td><td>
The frame name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXObject_ID">ID</a></td><td>
The identifier
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXObject_Name">Name</a></td><td>
The name
 (Inherited from <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_REF_TYPE_ATTRIBUTE">REF_TYPE_ATTRIBUTE</a></td><td>
The ref type attribute</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_REF_URI_ATTRIBUTE">REF_URI_ATTRIBUTE</a></td><td>
The ref uri attribute</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_AttributeType_RefSemantic">RefSemantic</a></td><td>
The reference semantic</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_CAEXBasicObject_Revision">Revision</a></td><td>
The revision
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_RX_Name">RX_Name</a></td><td>
The rx name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_RY_Name">RY_Name</a></td><td>
The ry name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_RZ_Name">RZ_Name</a></td><td>
The rz name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_CAEX_ClassModel_AttributeType_Unit">Unit</a></td><td>
The unit</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_X_Name">X_Name</a></td><td>
The x name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_xsdDataTypes">xsdDataTypes</a></td><td>
The XSD data types which are supported</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_Y_Name">Y_Name</a></td><td>
The y name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CAEX_ClassModel_AttributeType_Z_Name">Z_Name</a></td><td>
The z name</td></tr></table>&nbsp;
<a href="#attributetype-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_AddListItem">AddListItem</a></td><td>
Adds an additional list item attribute to the list attribute. If the List attribute already contains some items, the new item will have the same item type as the already existing items. If this is the first item, the sopecified itemType is used as the attribute data type. If no itemType is defined, the default datatype for the list item is "xs:string". The Item name is automatically set to the Index if the List attribute is an orderd list, otherwise the defined itemName is used.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_All">All</a></td><td>
Returns a flat list of all attributes of an object, nested attributes inclusive.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_AttributeEquals">AttributeEquals</a></td><td>
Compare two Attribute Types (CAEXPath, AttributeDataType, AttributeUnit, AttributeValue, Nested Attributes)
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_AttributesEquals">AttributesEquals</a></td><td>
Compare all Attributes of two Objects with Attributes
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_CaexObjectComparer_CaexEquals">CaexEquals</a></td><td>
Compare the CAEXPath of two CaexBasicObjects.
 (Defined by <a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Clone_Save__1">Clone_Save(T)</a></td><td>
Clones a CAEX Object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_ConvertToListAttribute">ConvertToListAttribute</a></td><td>
Changes the semantic of the specified attribute and converts to a list attribute. A first item is added to the List attribute which is initialized with valued from the converted attribute. If the Attribute is already a list attribute or the attribute contains child attributes it will not be converted.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard</a></td><td>
Copies the XML node's outer xml text to the clipboard. The Data format string is set to "CAEX".
 (Defined by <a href="T_AMLEngineExtensions_AutomationMLClipboard">AutomationMLClipboard</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_CreateListAttribute">CreateListAttribute</a></td><td>
Creates a new list attribute for an element which can have attributes.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_Facet">Facet</a></td><td>
If the attribute is an attribute of a facet, the facet internal element is returned; otherwise `null` is returned.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_FacetAttributes">FacetAttributes</a></td><td>
gets all facet attributes which can be related to the specified source attribute. if a relation is not defined, no elements are returned.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_FindAttributeWithPath">FindAttributeWithPath</a></td><td>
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
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAllLibraryClasses">GetAllLibraryClasses</a></td><td>
Get all library classes withing a given Library object or CAEX-Class Object
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAllParentInternalElements">GetAllParentInternalElements</a></td><td>
Gets all parents in correct order from root parent element to obj excluding the element itself.
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_GetAncestors__1">GetAncestors(T)</a></td><td>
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
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_IsFacetAttribute">IsFacetAttribute</a></td><td>
Determines, if the attribute is an attribute of a facet.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_IsListAttribute">IsListAttribute</a></td><td>
Determines whether the specified attribute is a list attribute.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_IsOrderedListAttribute">IsOrderedListAttribute</a></td><td>
Determines whether the specified attribute is an ordered list attribute
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_MakeListAttribute">MakeListAttribute</a></td><td>
Changes the semantic of the specified attribute and converts it to a list attribute. If the Attribute is already a list attribute or the attribute contains child attributes it will not be converted.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Name">Name</a></td><td>
Get the Name of the specified object.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_SpecificExtensions_New_Revision">New_Revision</a></td><td>
Creates a new Revision object including dataTime and AuthorName
 (Defined by <a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_NavigationExtensions_OwnerDocument">OwnerDocument</a></td><td>
returns a CAEXDocument of an XML node
 (Defined by <a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Remove">Remove</a></td><td>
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
 (Defined by <a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_SourceAttribute">SourceAttribute</a></td><td>
If the specified attribute is defined in a facet, the corresponding source attribute is returned. If the specified attribute is a sub attribute of an attribute, defined in a facet, the corresponding sub attribute of the source attribute is returned. If the specified attribute is not contained in a facet `null` is returned.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_Values">Values</a></td><td>
Gets the values of all items in the list attribute
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr></table>&nbsp;
<a href="#attributetype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />