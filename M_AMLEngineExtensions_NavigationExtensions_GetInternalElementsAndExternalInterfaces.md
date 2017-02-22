# NavigationExtensions.GetInternalElementsAndExternalInterfaces Method 
 

Get all internal elements and interfaces of the given CAEXObject as flat list

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void GetInternalElementsAndExternalInterfaces(
	this CAEXObject obj,
	List<CAEXObject> IesAndIfs
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub GetInternalElementsAndExternalInterfaces ( 
	obj As CAEXObject,
	IesAndIfs As List(Of CAEXObject)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void GetInternalElementsAndExternalInterfaces(
	CAEXObject^ obj, 
	List<CAEXObject^>^ IesAndIfs
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void GetInternalElementsAndExternalInterfaces(
	CAEXObject obj,
	List<CAEXObject> IesAndIfs
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the member element CAEXObject, either internal element or external interface</dd><dt>IesAndIfs</dt><dd>Type: System.Collections.Generic.List(<a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>)<br />the list to be returned.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />