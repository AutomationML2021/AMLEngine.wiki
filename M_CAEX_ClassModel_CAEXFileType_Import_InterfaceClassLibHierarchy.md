# CAEXFileType.Import_InterfaceClassLibHierarchy Method 
 

Importing an InterfaceClassLibHierarchy from another document context. Unlike <a href="M_CAEX_ClassModel_CAEXFileType_Insert_InterfaceClassLibHierarchy">Insert_InterfaceClassLibHierarchy(InterfaceClassLibType)</a> InterfaceClassLibHierarchy's that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InterfaceClassLibType Import_InterfaceClassLibHierarchy(
	InterfaceClassLibType interfaceClassLib
)
```

**VB**<br />
``` VB
Public Function Import_InterfaceClassLibHierarchy ( 
	interfaceClassLib As InterfaceClassLibType
) As InterfaceClassLibType
```

**C++**<br />
``` C++
public:
InterfaceClassLibType^ Import_InterfaceClassLibHierarchy(
	InterfaceClassLibType^ interfaceClassLib
)
```

**J#**<br />
``` J#
public InterfaceClassLibType Import_InterfaceClassLibHierarchy(
	InterfaceClassLibType interfaceClassLib
)
```


#### Parameters
&nbsp;<dl><dt>interfaceClassLib</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassLibType">CAEX_ClassModel.InterfaceClassLibType</a><br />The InterfaceClassLibHierarchy to import to this document</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InterfaceClassLibType">InterfaceClassLibType</a><br />New InterfaceClassLibType, inserted in the CAEXFile.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />