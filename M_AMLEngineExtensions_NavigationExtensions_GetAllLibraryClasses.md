# NavigationExtensions.GetAllLibraryClasses Method 
 

Get all library classes withing a given Library object or CAEX-Class Object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void GetAllLibraryClasses(
	this CAEXObject obj,
	List<CAEXObject> ClassesList
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub GetAllLibraryClasses ( 
	obj As CAEXObject,
	ClassesList As List(Of CAEXObject)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void GetAllLibraryClasses(
	CAEXObject^ obj, 
	List<CAEXObject^>^ ClassesList
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void GetAllLibraryClasses(
	CAEXObject obj,
	List<CAEXObject> ClassesList
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the member element CAEXObject, either SystemUnitClassLib, RoleClassLib or InterfaceClassLib</dd><dt>ClassesList</dt><dd>Type: System.Collections.Generic.List(<a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>)<br />the list of classes to be returned.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />