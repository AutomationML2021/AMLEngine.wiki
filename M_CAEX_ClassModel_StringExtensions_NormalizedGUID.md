# StringExtensions.NormalizedGUID Method 
 

string extension method to check if it as guid

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string NormalizedGUID(
	this string stringGuid
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function NormalizedGUID ( 
	stringGuid As String
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ NormalizedGUID(
	String^ stringGuid
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String NormalizedGUID(
	String stringGuid
)
```


#### Parameters
&nbsp;<dl><dt>stringGuid</dt><dd>Type: System.String<br />The stringGuid.</dd></dl>

#### Return Value
Type: String<br />`true` if the specified expression is unique identifier; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type String. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_StringExtensions">StringExtensions Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />