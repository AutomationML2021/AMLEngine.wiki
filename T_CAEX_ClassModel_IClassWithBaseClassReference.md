# IClassWithBaseClassReference Interface
 

Interface IClassWithBaseClassReference

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public interface IClassWithBaseClassReference : IObjectWithAttributes
```

**VB**<br />
``` VB
Public Interface IClassWithBaseClassReference
	Inherits IObjectWithAttributes
```

**C++**<br />
``` C++
public interface class IClassWithBaseClassReference : IObjectWithAttributes
```

**J#**<br />
``` J#
public interface IClassWithBaseClassReference extends IObjectWithAttributes
```

The IClassWithBaseClassReference type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_BaseClass">BaseClass</a></td><td>
Gets or sets the base class for this instance. if another base class is set, the value is overwritten.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_ClassName">ClassName</a></td><td>
Gets the name of the CAEXObject.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IObjectWithAttributes_FrameAttribute">FrameAttribute</a></td><td>
Gets the Frame attribute
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_GetRefBaseClassPath">GetRefBaseClassPath</a></td><td>
Gets the RefBaseClassPath attribute.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_IDValue">IDValue</a></td><td>
Gets the identifier value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_ReferencedClassName">ReferencedClassName</a></td><td>
Gets the name (not the full path) of the referenced base class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_ReferencedClassPath">ReferencedClassPath</a></td><td>
Gets the full path of the referenced base class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IObjectWithAttributes_RefURIAttribute">RefURIAttribute</a></td><td>
Gets the REFURI attribute
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IClassWithBaseClassReference_SetRefBaseClassPath">SetRefBaseClassPath</a></td><td> **Obsolete. **
Sets the value for the RefBaseClassPath attribute</td></tr></table>&nbsp;
<a href="#iclasswithbaseclassreference-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_GetAttribute">GetAttribute</a></td><td>
Gets the attribute with the specified name.
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_getAttributeField">getAttributeField</a></td><td>
Get the whole attribute field containing a collection of all attributes of this object.
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_GetDerivedAttributes">GetDerivedAttributes</a></td><td>
Obtain a list of attributes that are derived from base classes. The List will also contain the elements own attributes, if it is specified (default). ///
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IClassWithBaseClassReference_GetReferenceHierarchy__1">GetReferenceHierarchy(T)</a></td><td>
Gets the reference (Inheritance) hierarchy including the actual class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_Insert_Attribute">Insert_Attribute</a></td><td>
Inserting an attribute element to this class
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_New_Attribute">New_Attribute</a></td><td>
Adding a new Attribute to this object.
 (Inherited from <a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes</a>.)</td></tr></table>&nbsp;
<a href="#iclasswithbaseclassreference-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_All">All</a></td><td>
Returns a flat list of all attributes of an object, nested attributes inclusive.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom_2">ClassIsDerivedFrom(String)</a></td><td>Overloaded.  
Determines, if the specified class is directly or indirectly (across multiple generations) a descendant of the class, which is uniquely identified wird the specified baseClass path. The base class path or the referenced class path may contain alias identifiers. If alias identifiers are present, the method tries to load the externaly referenced document. If a referenced document is loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path
 (Defined by <a href="T_AMLEngineExtensions_ExternalReferenceDocumentExtensions">ExternalReferenceDocumentExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom_1">ClassIsDerivedFrom(CAEXObject)</a></td><td>Overloaded.  
Determines, if the specified class is directly or indirectly (across multiple generations) a descendant of the specified base class. This method can be used, if the classes are distributed over different caex documents, the documents should be referenced by external references and alias references. If a referenced document needs to be loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path.
 (Defined by <a href="T_AMLEngineExtensions_ExternalReferenceDocumentExtensions">ExternalReferenceDocumentExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_CreateListAttribute">CreateListAttribute</a></td><td>
Creates a new list attribute for an element which can have attributes.
 (Defined by <a href="T_AML_ListAttribute_ListAttribute">ListAttribute</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_AutomationMLObjects_FacetType_FindAttributeWithPath">FindAttributeWithPath</a></td><td>
Tries to find an attribute among the attributes of the specified objectWithAttributes which is uniquely identified with the specified attribute path. The attribute path should be a concatenation of names of nested attributes - don't use the full node path to locate an attribute with this method <a href="P_CAEX_ClassModel_AttributeType_AttributePath">AttributePath</a>.
 (Defined by <a href="T_CAEX_ClassModel_AutomationMLObjects_FacetType">FacetType</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttribute">GetAttribute(String)</a></td><td>Overloaded.  
Finds an attribute with a given name.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_GetAttribute">GetAttribute(String)</a></td><td>Overloaded.  
Gets the attribute with the specified name.
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttributeValue">GetAttributeValue</a></td><td>
Returns an attribute value of a given attribute name.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_MappingExtension_GetOwnAndDerivedAttributes">GetOwnAndDerivedAttributes</a></td><td>
Get all Attributes of the CAEXObjects, including all own and derived attributes
 (Defined by <a href="T_AMLEngineExtensions_MappingExtension">MappingExtension</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_2">SetAttributeValue(String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist) as child of the parent object parameter.
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue">SetAttributeValue(String, Double)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist) as child of the parent object parameter. Sets the AttributeDataType to xs:double
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_3">SetAttributeValue(String, String, String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist).
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_1">SetAttributeValue(String, Double, Double, String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist). Sets the AttributeDataType to xs:double
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CAEX_ClassModel_ObjectWithAttributes_SetAttributeValue_4">SetAttributeValue(String, String, String, String, String, String)</a></td><td>Overloaded.  
Sets an attribute value (creates attribute if it does not exist).
 (Defined by <a href="T_CAEX_ClassModel_ObjectWithAttributes">ObjectWithAttributes</a>.)</td></tr></table>&nbsp;
<a href="#iclasswithbaseclassreference-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />