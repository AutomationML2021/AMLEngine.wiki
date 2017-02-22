# MetaObjectInformation Class
 

MetaInformation which could be added to any CAEXObject, which holds information about a Writer and a Project. This Information should match with a WriterHeader assigned to the CAEXFileType-Node


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.MetaObjectInformation<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class MetaObjectInformation
```

**VB**<br />
``` VB
Public Class MetaObjectInformation
```

**C++**<br />
``` C++
public ref class MetaObjectInformation
```

**J#**<br />
``` J#
public class MetaObjectInformation
```

The MetaObjectInformation type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_AMLEngineExtensions_MetaObjectInformation__ctor">MetaObjectInformation</a></td><td>
Initializes a new instance of the MetaObjectInformation class</td></tr></table>&nbsp;
<a href="#metaobjectinformation-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_AMLEngineExtensions_MetaObjectInformation_WriterID">WriterID</a></td><td>
Writer specific ID - This ID should match with the Writer-ID found in the MetaInformation of the CAEXFile</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_AMLEngineExtensions_MetaObjectInformation_WriterObjectID">WriterObjectID</a></td><td>
Writer specific Object-ID - This ID is a writer specific identifier for the object</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_AMLEngineExtensions_MetaObjectInformation_WriterProjectID">WriterProjectID</a></td><td>
Writer specific ProjectID - This ID should match with the WriterProject-ID found in the MetaInformation of the CAEXFile</td></tr></table>&nbsp;
<a href="#metaobjectinformation-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">SetMetaObjectInformation</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">GetMetaObjectInformation</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation_1">GetMetaObjectInformation (related to Writer)</a><br />