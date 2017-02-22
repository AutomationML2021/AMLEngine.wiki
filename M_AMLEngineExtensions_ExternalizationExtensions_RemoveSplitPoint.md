# ExternalizationExtensions.RemoveSplitPoint Method 
 

Remove a split point defined for this object.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool RemoveSplitPoint(
	this CAEXObject cObj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RemoveSplitPoint ( 
	cObj As CAEXObject
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool RemoveSplitPoint(
	CAEXObject^ cObj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean RemoveSplitPoint(
	CAEXObject cObj
)
```


#### Parameters
&nbsp;<dl><dt>cObj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />(this) The CAEXObject where a split point should be removed.</dd></dl>

#### Return Value
Type: Boolean<br />True if not an error.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />