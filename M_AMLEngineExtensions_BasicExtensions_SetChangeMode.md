# BasicExtensions.SetChangeMode Method 
 

Sets or removes the change mode of the given CAEXBasicObject.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetChangeMode(
	this CAEXBasicObject obj,
	ChangeMode cm
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetChangeMode ( 
	obj As CAEXBasicObject,
	cm As ChangeMode
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void SetChangeMode(
	CAEXBasicObject^ obj, 
	ChangeMode cm
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void SetChangeMode(
	CAEXBasicObject obj,
	ChangeMode cm
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />the CAEXBasicObject</dd><dt>cm</dt><dd>Type: <a href="T_AMLEngineExtensions_ChangeMode">AMLEngineExtensions.ChangeMode</a><br />the ChangeMode</dd></dl>

#### Return Value
Type: <br />ChangeMode

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />