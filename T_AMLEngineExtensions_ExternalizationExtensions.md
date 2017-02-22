# ExternalizationExtensions Class
 

Extensions of the AMLEngine related to files as loading, saving, splitting, merging


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.ExternalizationExtensions<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class ExternalizationExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ExternalizationExtensions
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class ExternalizationExtensions abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class ExternalizationExtensions
```

The ExternalizationExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_AllReferencedPaths">AllReferencedPaths</a></td><td>
get all paths from all external references and the referenced documents</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom">CopyAttributesFrom(InterfaceClassType, InterfaceClassType, Boolean)</a></td><td>
copies all attribute and nested attributes of a given InterfaceClass to the calling InterfaceClass to another object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom_1">CopyAttributesFrom(InternalElementType, InternalElementType, Boolean)</a></td><td>
copies all attribute of a given InternalElement to the calling InternalElement including childs to another object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom_2">CopyAttributesFrom(RoleClassType, RoleClassType, Boolean)</a></td><td>
copies all attribute and nested attributes of a given RoleClass to the calling RoleClass to another object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyAttributesFrom_3">CopyAttributesFrom(SystemUnitClassType, SystemUnitClassType, Boolean)</a></td><td>
copies all attribute including nested attributes of a given SystemUnitClass to the calling SystemUnitClass to another object</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_CopyDataFromInternalElement">CopyDataFromInternalElement</a></td><td>
This function copies all attributes, the role class reference, SUC class reference and description from the sourc InternalElement of a given InternalElement to the calling InternalElement</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_DisposeCutPoints">DisposeCutPoints</a></td><td>
Free internal data structures.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElementIDs">GetAllInternalElementIDs</a></td><td>
Returns a list of all internal element IDs from all child internal elements (recursive)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements">GetAllInternalElements(CAEXFileType)</a></td><td>
Returns an Enumerable of all internal elements in a CAEXFile from all Instance Hierarchies and all SystemUnitClass Libraries</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements_1">GetAllInternalElements(InstanceHierarchyType)</a></td><td>
Returns an Enumerable of all internal elements in an Instance Hierarchy</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements_2">GetAllInternalElements(SystemUnitClassLibType)</a></td><td>
Returns an Enumerable of all internal elements in a SystemUnit ClassLib</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements_3">GetAllInternalElements(SystemUnitClassType)</a></td><td>
Returns an Enumerable of all internal elements below a given system Unit Class element (recursive)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalLinks">GetAllInternalLinks</a></td><td>
Get all internal links from an internal element and all child internal elements (recursive)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetFileNamePath">GetFileNamePath</a></td><td>
Retrieves the file name including full path out of the CAEX document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_GetIDFromReference">GetIDFromReference</a></td><td>
Get the ID part of a reference attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_ExternalInterface">Import_ExternalInterface</a></td><td>
Importing an ExternalInterface from another document context. Unlike method Insert_ExternalInterface(..) ExternalInterfaces that are coming from other files can be inserted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_ExternalReference">Import_ExternalReference</a></td><td>
Importing an InstanceHierarchy from another document context. Unlike method Insert_InstanceHierarchy(..) InstanceHierarchies that are coming from other files can be inserted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_InstanceHierarchy">Import_InstanceHierarchy</a></td><td>
Importing an InternalElement from another document context. Unlike method Insert_InternalElement(..) InternalElements that are coming from other files can be inserted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_InternalElement">Import_InternalElement(InstanceHierarchyType, InternalElementType)</a></td><td>
Importing an InternalElement from another document context. Unlike method Insert_InternalElement(..) InternalElements that are coming from other files can be inserted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Import_InternalElement_1">Import_InternalElement(InternalElementType, InternalElementType, Boolean)</a></td><td>
Importing an InternalElement from another document context. Unlike method Insert_InternalElement(..) InternalElements that are coming from other files can be inserted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Insert_ExternalReference">Insert_ExternalReference</a></td><td>
Insert an existing InstanceHierarchy.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Insert_InstanceHierarchy">Insert_InstanceHierarchy</a></td><td>
Insert an existing InstanceHierarchy.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_MakeExternalReferencesRelative">MakeExternalReferencesRelative(CAEXDocument)</a></td><td>
makes all absolute pathes of external reference relative</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_MakeExternalReferencesRelative_1">MakeExternalReferencesRelative(CAEXDocument, String)</a></td><td>
makes all absolute pathes of external reference relative</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Merge">Merge(CAEXDocument, List(String))</a></td><td>
Tries to get the absolute path of an CAEX doc and than merges all referenced AMLs into one. The path is examined by looking at 1. The xml document properties 2. The CAEXFile - FileName attribute</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_Merge_1">Merge(String, IEnumerable(String), List(String))</a></td><td>
Merge an aml document with a set of other documents. Resolves mirror objects, imports libraries and cleans up the external references</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_MergeAll_1">MergeAll(String, List(String))</a></td><td>
Takes one aml document, resolves the external references, merges them into one and makes it self sufficient.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_MergeAll">MergeAll(CAEXDocument, String, List(String))</a></td><td>
Takes one aml document, resolves the external references, merges them into one and makes it self sufficient.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_RemoveSplitPoint">RemoveSplitPoint</a></td><td>
Remove a split point defined for this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SaveSplitModelParts">SaveSplitModelParts(CAEXDocument, String, Boolean, Boolean)</a></td><td>
Split a model at defined split points, insert the appropriate ExternalReferences and proxy objects, save each of the parts split off and the remainder separately to file, and re-merge the parts split off for further processing as a whole, removing unneeded ExternalReferences again. Returns true if no error occurs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SaveSplitModelParts_1">SaveSplitModelParts(CAEXDocument, String, Boolean, Boolean, List(String))</a></td><td>
Split a model at defined split points, insert the appropriate ExternalReferences and proxy objects, save each of the parts split off and the remainder separately to file, and re-merge the parts split off for further processing as a whole, removing unneeded ExternalReferences again.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint">SetSplitPoint(InstanceHierarchyType, String, String)</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint_1">SetSplitPoint(InterfaceClassLibType, String, String)</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint_2">SetSplitPoint(InternalElementType, String, String)</a></td><td>
Record a split point for this object. Will be split off and written to file only by SaveSplitModelParts().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint_3">SetSplitPoint(RoleClassLibType, String, String)</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPoint_4">SetSplitPoint(SystemUnitClassLibType, String, String)</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalizationExtensions_SetSplitPointIfPossible">SetSplitPointIfPossible</a></td><td>
Record a split point for this object. Returns true if succeeded. Only allowed for objects of type InstanceHierarchy, InternalElement, SystemUnitClassLib, InterfaceClassLib, RoleClassLib. Will be split off and written to file only by SaveSplitModelParts().</td></tr></table>&nbsp;
<a href="#externalizationextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />