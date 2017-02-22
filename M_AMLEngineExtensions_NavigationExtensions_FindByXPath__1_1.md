# NavigationExtensions.FindByXPath(*T*) Method (CAEXFileType, String)
 

Searches an object in the whole document that has the given Path. The search bases on XPath and is slow. For speed optimization, use FindFastByPath instead. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static T FindByXPath<T>(
	this CAEXFileType caexFile,
	string path
)
where T : CAEXBasicObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindByXPath(Of T As CAEXBasicObject) ( 
	caexFile As CAEXFileType,
	path As String
) As T
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : CAEXBasicObject
static T FindByXPath(
	CAEXFileType^ caexFile, 
	String^ path
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>caexFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The root of the AML file</dd><dt>path</dt><dd>Type: System.String<br />The absolute path to an object</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The target type</dd></dl>

#### Return Value
Type: *T*<br />The object if found, null if not

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_NavigationExtensions_FindByXPath">FindByXPath Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />