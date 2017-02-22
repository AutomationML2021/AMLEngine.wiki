# NavigationExtensions.OwnerDocument Method 
 

returns a CAEXDocument of an XML node

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXDocument OwnerDocument(
	this TypeBase elem
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function OwnerDocument ( 
	elem As TypeBase
) As CAEXDocument
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXDocument^ OwnerDocument(
	TypeBase^ elem
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXDocument OwnerDocument(
	TypeBase elem
)
```


#### Parameters
&nbsp;<dl><dt>elem</dt><dd>Type: TypeBase<br />XML element</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a><br />CAEXDocument

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type TypeBase. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />