# NavigationExtensions.FindByID Method (CAEXBasicObject, String)
 

Searches an object starting from the given CAEXBasicObject that has the given ID, the expected type must be casted in the source code. This search bases on XPath and is slow.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXBasicObject FindByID(
	this CAEXBasicObject obj,
	string guid
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindByID ( 
	obj As CAEXBasicObject,
	guid As String
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXBasicObject^ FindByID(
	CAEXBasicObject^ obj, 
	String^ guid
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXBasicObject FindByID(
	CAEXBasicObject obj,
	String guid
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The parent object. Only children of this object are considered</dd><dt>guid</dt><dd>Type: System.String<br />The ID to search for</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />The found object from type T or null if none is found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_NavigationExtensions_FindByID">FindByID Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />