# CAEXFileType.Import_InstanceHierarchy Method 
 

Importing an InstanceHierarchy from another document context. Unlike <a href="M_CAEX_ClassModel_CAEXFileType_Insert_InstanceHierarchy">Insert_InstanceHierarchy(InstanceHierarchyType)</a> InstanceHierarchy's that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InstanceHierarchyType Import_InstanceHierarchy(
	InstanceHierarchyType instanceHierarchy
)
```

**VB**<br />
``` VB
Public Function Import_InstanceHierarchy ( 
	instanceHierarchy As InstanceHierarchyType
) As InstanceHierarchyType
```

**C++**<br />
``` C++
public:
InstanceHierarchyType^ Import_InstanceHierarchy(
	InstanceHierarchyType^ instanceHierarchy
)
```

**J#**<br />
``` J#
public InstanceHierarchyType Import_InstanceHierarchy(
	InstanceHierarchyType instanceHierarchy
)
```


#### Parameters
&nbsp;<dl><dt>instanceHierarchy</dt><dd>Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">CAEX_ClassModel.InstanceHierarchyType</a><br />The InstanceHierarchy to import to this document</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">InstanceHierarchyType</a><br />New InstanceHierarchyType, inserted in the CAEXFile.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />