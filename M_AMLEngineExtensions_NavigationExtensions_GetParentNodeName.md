# NavigationExtensions.GetParentNodeName Method 
 

Returns the AML node name of the parent

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetParentNodeName(
	this CAEXBasicObject obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetParentNodeName ( 
	obj As CAEXBasicObject
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetParentNodeName(
	CAEXBasicObject^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetParentNodeName(
	CAEXBasicObject obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The child AML object</dd></dl>

#### Return Value
Type: String<br />The AML node name or an empty string in case of an error

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />