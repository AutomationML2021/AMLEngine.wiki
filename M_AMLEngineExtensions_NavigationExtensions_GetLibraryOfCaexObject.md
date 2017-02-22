# NavigationExtensions.GetLibraryOfCaexObject Method 
 

Gets the library of any caex object.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXObject GetLibraryOfCaexObject(
	this CAEXBasicObject obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetLibraryOfCaexObject ( 
	obj As CAEXBasicObject
) As CAEXObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXObject^ GetLibraryOfCaexObject(
	CAEXBasicObject^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXObject GetLibraryOfCaexObject(
	CAEXBasicObject obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />The object.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a><br />The Library CAEX Object, which contains the object.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />