# ExternalizationExtensions.Import_InstanceHierarchy Method 
 

Importing an InternalElement from another document context. Unlike method Insert_InternalElement(..) InternalElements that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void Import_InstanceHierarchy(
	this CAEXFileType file,
	InstanceHierarchyType instHier
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Import_InstanceHierarchy ( 
	file As CAEXFileType,
	instHier As InstanceHierarchyType
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void Import_InstanceHierarchy(
	CAEXFileType^ file, 
	InstanceHierarchyType^ instHier
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void Import_InstanceHierarchy(
	CAEXFileType file,
	InstanceHierarchyType instHier
)
```


#### Parameters
&nbsp;<dl><dt>file</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The CAEXFile (this) to import to.</dd><dt>instHier</dt><dd>Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">CAEX_ClassModel.InstanceHierarchyType</a><br />The InternalElement to import.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />