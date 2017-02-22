# StringExtensions.IsInterfacePathWithInterface Method 
 

Determines whether [is interface path with interface] [the specified path].

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsInterfacePathWithInterface(
	this string path,
	string interfaceName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsInterfacePathWithInterface ( 
	path As String,
	interfaceName As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsInterfacePathWithInterface(
	String^ path, 
	String^ interfaceName
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsInterfacePathWithInterface(
	String path,
	String interfaceName
)
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: System.String<br />The path.</dd><dt>interfaceName</dt><dd>Type: System.String<br />Name of the interface.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if [is interface path with interface] [the specified path]; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type String. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_StringExtensions">StringExtensions Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />