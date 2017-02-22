# BasicExtensions.RemoveSubElements(*T*) Method 
 

Removes all InternalElement and ExternalInterface Elements from a SystemUnit Class.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static T RemoveSubElements<T>(
	this CAEXObject obj
)
where T : CAEXObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RemoveSubElements(Of T As CAEXObject) ( 
	obj As CAEXObject
) As T
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : CAEXObject
static T RemoveSubElements(
	CAEXObject^ obj
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />The object whose subElements will be removed</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of Object</dd></dl>

#### Return Value
Type: *T*<br />The object whose subElements have been removed

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />