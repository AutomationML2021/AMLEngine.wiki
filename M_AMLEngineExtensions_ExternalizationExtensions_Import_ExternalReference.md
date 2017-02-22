# ExternalizationExtensions.Import_ExternalReference Method 
 

Importing an InstanceHierarchy from another document context. Unlike method Insert_InstanceHierarchy(..) InstanceHierarchies that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void Import_ExternalReference(
	this CAEXFileType file,
	ExternalReferenceType extRef
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Import_ExternalReference ( 
	file As CAEXFileType,
	extRef As ExternalReferenceType
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void Import_ExternalReference(
	CAEXFileType^ file, 
	ExternalReferenceType^ extRef
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void Import_ExternalReference(
	CAEXFileType file,
	ExternalReferenceType extRef
)
```


#### Parameters
&nbsp;<dl><dt>file</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The CAEXFile (this) to import to.</dd><dt>extRef</dt><dd>Type: <a href="T_CAEX_ClassModel_ExternalReferenceType">CAEX_ClassModel.ExternalReferenceType</a><br />The InstanceHierarchy to import.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />