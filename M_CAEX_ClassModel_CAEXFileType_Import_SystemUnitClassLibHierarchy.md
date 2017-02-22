# CAEXFileType.Import_SystemUnitClassLibHierarchy Method 
 

Importing a SystemUnitClassLib from another document context. Unlike method Insert_SystemUnitClassLibHierarchy(..) SystemUnitClassLibs that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public SystemUnitClassLibType Import_SystemUnitClassLibHierarchy(
	SystemUnitClassLibType systemUnitClassLib
)
```

**VB**<br />
``` VB
Public Function Import_SystemUnitClassLibHierarchy ( 
	systemUnitClassLib As SystemUnitClassLibType
) As SystemUnitClassLibType
```

**C++**<br />
``` C++
public:
SystemUnitClassLibType^ Import_SystemUnitClassLibHierarchy(
	SystemUnitClassLibType^ systemUnitClassLib
)
```

**J#**<br />
``` J#
public SystemUnitClassLibType Import_SystemUnitClassLibHierarchy(
	SystemUnitClassLibType systemUnitClassLib
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClassLib</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassLibType">CAEX_ClassModel.SystemUnitClassLibType</a><br />The SystemUnitClassLib to import to this document</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_SystemUnitClassLibType">SystemUnitClassLibType</a><br />New SystemUnitClassLib, inserted in the CAEXFile.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />