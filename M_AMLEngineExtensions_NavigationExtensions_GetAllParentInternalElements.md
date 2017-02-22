# NavigationExtensions.GetAllParentInternalElements Method 
 

Gets all parents in correct order from root parent element to obj excluding the element itself.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static List<InternalElementType> GetAllParentInternalElements(
	this CAEXObject obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetAllParentInternalElements ( 
	obj As CAEXObject
) As List(Of InternalElementType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static List<InternalElementType^>^ GetAllParentInternalElements(
	CAEXObject^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static List<InternalElementType> GetAllParentInternalElements(
	CAEXObject obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />The object to get the parents from.</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>)<br />Sorted list from root to element with parents in between.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />