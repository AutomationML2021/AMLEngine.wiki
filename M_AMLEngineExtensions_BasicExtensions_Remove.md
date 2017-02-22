# BasicExtensions.Remove Method 
 

Deletes the object from the AML document.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void Remove(
	this TypeBase obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Remove ( 
	obj As TypeBase
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void Remove(
	TypeBase^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void Remove(
	TypeBase obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: TypeBase<br />The object itself will be removed from the document</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type TypeBase. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />