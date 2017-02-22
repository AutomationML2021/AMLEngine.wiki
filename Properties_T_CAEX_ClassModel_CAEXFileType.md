# CAEXFileType Properties
 

The <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_CaexSchemaLocation">CaexSchemaLocation</a></td><td>
field for CAEX Schema reference</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Copyright">Copyright</a></td><td>
Get the CopyrightType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Description">Description</a></td><td>
Get the description of this object. The returned object is null when no description element is found!
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_IDHashList">IDHashList</a></td><td> **Obsolete. **
A list of all CAEX object instances in the whole CAEX-Document which have an ID, providing the pair "ID" and "CAEXObject". This was the basis for the fast search methods <a href="M_CAEX_ClassModel_CAEXFileType_FindFastByID">FindFastByID(String, Boolean)</a> until Version 2.1 of the AMLEngine. The update of this list is done calling the method <a href="M_CAEX_ClassModel_CAEXFileType_UpdateCAEXObjectHashListsFastWithoutValidation">UpdateCAEXObjectHashListsFastWithoutValidation()</a> this is not done automatically! 

## Remarks
This IDHashList is not used for fast search methods anymore. The Fast Search is based on the new <a href="P_CAEX_ClassModel_Validation_CAEXTables_IDTable">IDTable</a> which contains the XMLElements and not the CAEXWrappers around the XmlElements. It is still possible to use this Property, it will be rebuild from the IDTable but creates additional overhead to build and store the CAEXWrappers around the XmlElements.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Node</td><td> (Inherited from TypeBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfAllObjects">NumberOfAllObjects</a></td><td>
number of all checked objects</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfAttributes">NumberOfAttributes</a></td><td>
number of checked Attributes</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfInterfaceClasses">NumberOfInterfaceClasses</a></td><td>
number of checked InterfaceClasses</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfInterfaceInstances">NumberOfInterfaceInstances</a></td><td>
Gets the number of interface instances.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfInternalElements">NumberOfInternalElements</a></td><td>
number of InternalElements</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfLinks">NumberOfLinks</a></td><td>
number of checked Links</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfRoleClasses">NumberOfRoleClasses</a></td><td>
number of checked RoleClasses</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_NumberOfSystemUnitClasses">NumberOfSystemUnitClasses</a></td><td>
number of checked SystemUnitClasses</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_PathHashList">PathHashList</a></td><td> **Obsolete. **
A list of all CAEX object classes in the whole document, providing the pair "Path" and <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. This was the basis for the fast search methods <a href="M_CAEX_ClassModel_CAEXFileType_FindFastByPath">FindFastByPath(String, Boolean)</a> until Version 2.1 of the AMLEngine. The update of this list is done calling the method <a href="M_CAEX_ClassModel_CAEXFileType_UpdateCAEXObjectHashListsFastWithoutValidation">UpdateCAEXObjectHashListsFastWithoutValidation()</a> this is not done automatically! 

## Remarks
This PathHashList is not used for fast search methods anymore. The Fast Search is based on the new <a href="P_CAEX_ClassModel_Validation_CAEXTables_PathTable">PathTable</a> which contains the XMLElements and not the CAEXWrappers around the XmlElements. It is still possible to use this Property, it will be rebuild from the PathTable but creates additional overhead to build and store the CAEXWrappers around the XmlElements.

#### Field Value
Type: <br />The path hash list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CAEX_ClassModel_CAEXFileType_StaticInfo">StaticInfo</a></td><td>
Gets the static information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_CAEXBasicObject_Version">Version</a></td><td>
Get the VersionType of this header object.
 (Inherited from <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>.)</td></tr></table>&nbsp;
<a href="#caexfiletype-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />