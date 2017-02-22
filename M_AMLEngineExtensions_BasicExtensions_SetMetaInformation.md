# BasicExtensions.SetMetaInformation Method (CAEXFileType, MetaInformation)
 

This method is a short version of the setMetaInformation. Metadata with identical WriterID is replaced.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetMetaInformation(
	this CAEXFileType myCAEXFile,
	MetaInformation m
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetMetaInformation ( 
	myCAEXFile As CAEXFileType,
	m As MetaInformation
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void SetMetaInformation(
	CAEXFileType^ myCAEXFile, 
	MetaInformation^ m
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void SetMetaInformation(
	CAEXFileType myCAEXFile,
	MetaInformation m
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the CAEXFile</dd><dt>m</dt><dd>Type: <a href="T_AMLEngineExtensions_MetaInformation">AMLEngineExtensions.MetaInformation</a><br />the struct MetaInformation</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_SetMetaInformation">SetMetaInformation Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />