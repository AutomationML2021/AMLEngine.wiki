# NavigationExtensions.FindByXPath Method (CAEXBasicObject, String)
 

Searches a CAEXBasicObject from the given xPath, you must cast the returned CAEXBasicObject into the type you expect. The search bases on XPath and is slow. For speed optimization, use FindFastByPath instead. If your CAEX file has changed, update the hash tables before using this function using updateCAEXObjectHashLists before.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXBasicObject FindByXPath(
	this CAEXBasicObject obj,
	string xPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindByXPath ( 
	obj As CAEXBasicObject,
	xPath As String
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXBasicObject^ FindByXPath(
	CAEXBasicObject^ obj, 
	String^ xPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXBasicObject FindByXPath(
	CAEXBasicObject obj,
	String xPath
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The root of the AML subtree to search</dd><dt>xPath</dt><dd>Type: System.String<br />The search path</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />The object if found, null if not

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_NavigationExtensions_FindByXPath">FindByXPath Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />