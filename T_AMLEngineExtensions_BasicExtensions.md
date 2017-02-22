# BasicExtensions Class
 

Helper class containing useful methods for handling aml documents


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.BasicExtensions<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class BasicExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class BasicExtensions
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class BasicExtensions abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class BasicExtensions
```

The BasicExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddInstance">AddInstance</a></td><td>
Inserts a new class instance to the parentInternalElement. If there are existing instances of the same Type, the Element is inserted after the last Element of that Type. Before Insertion, the Uniqueness of the Name among the siblings of that Type is checked.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddInternalElement">AddInternalElement</a></td><td>
Add an internalElement to the parentInstanceHierarchy. If there are existing internalElements, the Element is inserted after the last Child. Before Insertion, the Uniqueness of the Name among the children is checked.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddNewInternalElement">AddNewInternalElement(InstanceHierarchyType, String)</a></td><td>
Creates a new InternalElement and inserts it after the last InternalElement of the parent InstanceHierarchy if the elementName is unique among the childs. The ChangeMode is set to the Value 'Create'</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_AddNewInternalElement_1">AddNewInternalElement(SystemUnitClassType, String)</a></td><td>
Creates a new InternalElement and inserts it after the last InternalElement of the parent if the elementName is unique among the childs. The ChangeMode is set to the Value 'Create'</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_All">All</a></td><td>
Returns a flat list of all attributes of an object, nested attributes inclusive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_ClearMetaInformation">ClearMetaInformation</a></td><td>
Removes all "Writer Header" specific meta information out of this CAEX file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Clone_Save__1">Clone_Save(T)</a></td><td>
Clones a CAEX Object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_DeleteMetaInformation">DeleteMetaInformation</a></td><td>
This function deletes any existing meta information corresponding to the writerID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllFullRolePathNamesForRequiredRoles">GetAllFullRolePathNamesForRequiredRoles</a></td><td>
Gets all full role path names of the required roles for the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllFullRolePathNamesForSupportedRoles">GetAllFullRolePathNamesForSupportedRoles</a></td><td>
Gets all full role path names of the supported roles for the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllRoleNamesForRequiredRoles">GetAllRoleNamesForRequiredRoles</a></td><td>
Gets all role names of the required roles for the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAllRoleNamesForSupportedRoles">GetAllRoleNamesForSupportedRoles</a></td><td>
Gets all role names of the supported roles for the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttribute">GetAttribute(IObjectWithAttributes, String)</a></td><td>
Finds an attribute with a given name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttribute_1">GetAttribute(MemberElement_Attribute, String)</a></td><td>
Finds an attribute with a given name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAttributeValue">GetAttributeValue</a></td><td>
Returns an attribute value of a given attribute name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetAutomationMLVersion">GetAutomationMLVersion</a></td><td>
Returns the AutomationML Version of CAEX-File. This string is automatically be set by the AutomationML engine while creating a new CAEX document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetChangeMode">GetChangeMode</a></td><td>
Returns the change mode out of the given CAEXBasicObject.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetClassName">GetClassName(InterfaceClassType)</a></td><td>
Returns the class name of the given external interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetClassName_1">GetClassName(InternalElementType)</a></td><td>
Returns the class name of the given InternalElement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetFullClassName">GetFullClassName(InterfaceClassType)</a></td><td>
Returns the full class name of the given external interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetFullClassName_1">GetFullClassName(InternalElementType)</a></td><td>
Returns the class name of the given InternalElement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaInformation">GetMetaInformation(CAEXFileType)</a></td><td>
This methods returns an Enumeration of all "WriterHeader" meta information out of an existing AutomationML file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaInformation_1">GetMetaInformation(CAEXFileType, String)</a></td><td>
This function returns the MetaInformation corresponding to the writerID, otherwise null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">GetMetaObjectInformation(CAEXObject)</a></td><td>
this methods returns the meta information out of an existing AutomationML file for an AutomationML Object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation_1">GetMetaObjectInformation(CAEXObject, String)</a></td><td>
this methods returns the meta information out of an existing AutomationML file for an AutomationML Object and a specific Writer-ID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetParent">GetParent</a></td><td>
Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must cast the result in your own code.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseClassPath">GetRefBaseClassPath(InterfaceClassType)</a></td><td>
Get the RefBaseClassPath of the given external interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseClassPath_1">GetRefBaseClassPath(RoleClassType)</a></td><td>
Get the ClassPath of a RoleClass (Inheritance Relation)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseClassPath_2">GetRefBaseClassPath(SystemUnitClassType)</a></td><td>
Get the ClassPath of a SystemUnitClassType (Inheritance Relation)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRefBaseSystemUnitPath">GetRefBaseSystemUnitPath</a></td><td>
Returns the path of the referenced SystemUnitClass with path information, or an empty string if not available.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetRoleName">GetRoleName</a></td><td>
Gets the role name of the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_GetWriterHeader">GetWriterHeader</a></td><td>
This methods returns an Enumeration of all "WriterHeader" meta information out of an existing AutomationML file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasColladaInterface">HasColladaInterface</a></td><td>
Determines whether the specified systemUnitClass has a collada interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasPLCOpenInterface">HasPLCOpenInterface</a></td><td>
Determines whether the specified systemUnitClass has a PLCOpen interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference">HasRoleReference(InternalElementType, String)</a></td><td>
Checks, if a role reference is present in the RoleRequirements or the SupportedRoleClasses of the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference_1">HasRoleReference(SystemUnitClassType, RoleClassType)</a></td><td>
Checks, if a role reference to the RoleClass is present in the SupportedRoleClasses of the given systemUnitClass.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_HasRoleReference_2">HasRoleReference(SystemUnitClassType, String)</a></td><td>
Checks, if a role reference is present in the SupportedRoleClasses of the given systemUnitClass.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Name">Name</a></td><td>
Get the Name of the specified object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Remove">Remove</a></td><td>
Deletes the object from the AML document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_RemoveSubElements__1">RemoveSubElements(T)</a></td><td>
Removes all InternalElement and ExternalInterface Elements from a SystemUnit Class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_Replace__1">Replace(T)</a></td><td>
Replaces a CaexObject by another CaexObject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_ReplaceMetaInformation">ReplaceMetaInformation</a></td><td>
This function replaces any existing meta information corresponding to the identical oldWriterID with the new meta information defined in the newMetainformation</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_RoleReference">RoleReference</a></td><td>
returns the role reference if it is present in the RoleRequirements or the SupportedRoleClasses of the given internal element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetAutomationMLVersion">SetAutomationMLVersion</a></td><td>
Allows setting the AutomationML Version of CAEX-File. The version string is automatically be set by the AutomationML engine while creating a new CAEX document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetChangeMode">SetChangeMode</a></td><td>
Sets or removes the change mode of the given CAEXBasicObject.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaInformation">SetMetaInformation(CAEXFileType, MetaInformation)</a></td><td>
This method is a short version of the setMetaInformation. Metadata with identical WriterID is replaced.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaInformation_1">SetMetaInformation(CAEXFileType, String, String, String, String, String, String, String, String, String)</a></td><td>
This function sets the meta information required from AutomationML standard. If meta information about the same writerID already exists, this meta information is replaced. These information comprise source information about the AutomationML file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaInformationStandardAutomationMLLibrary">SetMetaInformationStandardAutomationMLLibrary</a></td><td>
This method labels this CAEX file as a standard AutomationML library coming from the AutomationML e.V. It removes all other meta information and should only be used from authorized persons in agreement with the AutomationML e.V.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">SetMetaObjectInformation(CAEXObject, MetaObjectInformation)</a></td><td>
this method is a short version of the setMetaInformation for any caex object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation_1">SetMetaObjectInformation(CAEXObject, String, String, String)</a></td><td>
this function sets the meta information to store tool specific object-IDs</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_BasicExtensions_SetRole">SetRole</a></td><td>
Sets the role class path of the provided InternalElement.</td></tr></table>&nbsp;
<a href="#basicextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />