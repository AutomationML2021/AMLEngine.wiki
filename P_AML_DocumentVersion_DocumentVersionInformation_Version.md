# DocumentVersionInformation.Version Property 
 

The document attribute "Version" shall define the version range of the referenced document.

**Namespace:**&nbsp;<a href="N_AML_DocumentVersion">AML.DocumentVersion</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public string Version { get; set; }
```

**VB**<br />
``` VB
Public Property Version As String
	Get
	Set
```

**C++**<br />
``` C++
public:
property String^ Version {
	String^ get ();
	void set (String^ value);
}
```

**J#**<br />
``` J#
/** @property */
public String get_Version()
/** @property */
public void set_Version(String value)

```


#### Property Value
Type: String<br />The version number shall have three numbers separated by ".". The three numbers define "main version", "minor version" and "revision".

## See Also


#### Reference
<a href="T_AML_DocumentVersion_DocumentVersionInformation">DocumentVersionInformation Class</a><br /><a href="N_AML_DocumentVersion">AML.DocumentVersion Namespace</a><br />