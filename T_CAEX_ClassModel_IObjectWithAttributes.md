# IObjectWithAttributes Interface
 

Interface that defines methods and properties that apply to all classes that are able to contain attributes.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public interface IObjectWithAttributes
```

**VB**<br />
``` VB
Public Interface IObjectWithAttributes
```

**C++**<br />
``` C++
public interface class IObjectWithAttributes
```

**J#**<br />
``` J#
public interface IObjectWithAttributes
```

The IObjectWithAttributes type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IObjectWithAttributes_FrameAttribute">FrameAttribute</a></td><td>
Gets the Frame attribute</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_IObjectWithAttributes_RefURIAttribute">RefURIAttribute</a></td><td>
Gets the REFURI attribute</td></tr></table>&nbsp;
<a href="#iobjectwithattributes-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_GetAttribute">GetAttribute</a></td><td>
Gets the attribute with the specified name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_getAttributeField">getAttributeField</a></td><td>
Get the whole attribute field containing a collection of all attributes of this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_GetDerivedAttributes">GetDerivedAttributes</a></td><td>
Obtain a list of attributes that are derived from base classes. The List will also contain the elements own attributes, if it is specified (default). ///</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_Insert_Attribute">Insert_Attribute</a></td><td>
Inserting an attribute element to this class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_IObjectWithAttributes_New_Attribute">New_Attribute</a></td><td>
Adding a new Attribute to this object.</td></tr></table>&nbsp;
<a href="#iobjectwithattributes-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_All">All</a></td><td>
Returns a flat list of all attributes of an object, nested attributes inclusive.
 (Defined by <a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_AML_ListAttribute_ListAttribute_CreateListAttribute">CreateListAttribute</a></td><td>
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
<a href="#iobjectwithattributes-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />