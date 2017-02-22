# NavigationExtensions.FindFastByPath Method (CAEXFileType, CAEXObject, String)
 

Performs a document wide fast search and returns a CAEXObject given by its ID. It is fast due to hash table support. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXObject FindFastByPath(
	this CAEXFileType myCAEXFile,
	CAEXObject cObj,
	string Path
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindFastByPath ( 
	myCAEXFile As CAEXFileType,
	cObj As CAEXObject,
	Path As String
) As CAEXObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXObject^ FindFastByPath(
	CAEXFileType^ myCAEXFile, 
	CAEXObject^ cObj, 
	String^ Path
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXObject FindFastByPath(
	CAEXFileType myCAEXFile,
	CAEXObject cObj,
	String Path
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the CAEX file</dd><dt>cObj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the parent CAEXObject calling the method, not the parent object of the search</dd><dt>Path</dt><dd>Type: System.String<br />the path ob the object which is subject of the search</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a><br />the found CAEXObject or null if not found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_NavigationExtensions_FindFastByPath">FindFastByPath Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />