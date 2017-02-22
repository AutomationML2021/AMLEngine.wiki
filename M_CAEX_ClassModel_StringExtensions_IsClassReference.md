# StringExtensions.IsClassReference Method 
 

Determines whether the specified attribute is an attribute, containing a class reference.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsClassReference(
	this string attributeName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsClassReference ( 
	attributeName As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsClassReference(
	String^ attributeName
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsClassReference(
	String attributeName
)
```


#### Parameters
&nbsp;<dl><dt>attributeName</dt><dd>Type: System.String<br />The name of the attribute.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if the specified attribute name is a class reference; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type String. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_StringExtensions">StringExtensions Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />