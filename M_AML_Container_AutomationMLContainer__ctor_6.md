# AutomationMLContainer Constructor (String, FileMode, FileAccess, FileShare)
 

Initializes a new instance of the <a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer</a> class using the specified container file to load or save the package.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public AutomationMLContainer(
	string containerFilePath,
	FileMode packageMode,
	FileAccess packageAccess,
	FileShare packageShare
)
```

**VB**<br />
``` VB
Public Sub New ( 
	containerFilePath As String,
	packageMode As FileMode,
	packageAccess As FileAccess,
	packageShare As FileShare
)
```

**C++**<br />
``` C++
public:
AutomationMLContainer(
	String^ containerFilePath, 
	FileMode packageMode, 
	FileAccess packageAccess, 
	FileShare packageShare
)
```

**J#**<br />
``` J#
public AutomationMLContainer(
	String containerFilePath,
	FileMode packageMode,
	FileAccess packageAccess,
	FileShare packageShare
)
```


#### Parameters
&nbsp;<dl><dt>containerFilePath</dt><dd>Type: System.String<br />The file path of the container file.</dd><dt>packageMode</dt><dd>Type: System.IO.FileMode<br />The file mode for the package file.</dd><dt>packageAccess</dt><dd>Type: System.IO.FileAccess<br />The file access mode for the package file.</dd><dt>packageShare</dt><dd>Type: System.IO.FileShare<br />The file share access mode for the package file, which controls access of other file streams to the same file.</dd></dl>

## See Also


#### Reference
<a href="T_AML_Container_AutomationMLContainer">AutomationMLContainer Class</a><br /><a href="Overload_AML_Container_AutomationMLContainer__ctor">AutomationMLContainer Overload</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />