# CAEXFileType.Import_RoleClassLibHierarchy Method 
 

Importing a RoleClassLib from another document context. Unlike method Insert_RoleClassLibHierarchy(..) RoleClassLibs that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public RoleClassLibType Import_RoleClassLibHierarchy(
	RoleClassLibType roleClassLib
)
```

**VB**<br />
``` VB
Public Function Import_RoleClassLibHierarchy ( 
	roleClassLib As RoleClassLibType
) As RoleClassLibType
```

**C++**<br />
``` C++
public:
RoleClassLibType^ Import_RoleClassLibHierarchy(
	RoleClassLibType^ roleClassLib
)
```

**J#**<br />
``` J#
public RoleClassLibType Import_RoleClassLibHierarchy(
	RoleClassLibType roleClassLib
)
```


#### Parameters
&nbsp;<dl><dt>roleClassLib</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleClassLibType">CAEX_ClassModel.RoleClassLibType</a><br />The RoleClassLib to import to this document</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_RoleClassLibType">RoleClassLibType</a><br />New RoleClass Lib, inserted in the CAEXFile

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />