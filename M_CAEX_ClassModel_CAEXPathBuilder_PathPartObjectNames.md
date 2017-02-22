# CAEXPathBuilder.PathPartObjectNames Method 
 

Returns the Path Part object names of a caex Path. If any object name contains a path separator character the path part is enclosed in square brackets '[', ']'. The square brackets are removed from the object name in the returned result (default behavior). If keepPathPartBrackets is set to true, square brackets are not removed.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> PathPartObjectNames(
	string path,
	bool keepPathPartBrackets = false
)
```

**VB**<br />
``` VB
Public Shared Function PathPartObjectNames ( 
	path As String,
	Optional keepPathPartBrackets As Boolean = false
) As IEnumerable(Of String)
```

**C++**<br />
``` C++
public:
static IEnumerable<String^>^ PathPartObjectNames(
	String^ path, 
	bool keepPathPartBrackets = false
)
```

**J#**<br />
``` J#
public static IEnumerable<String> PathPartObjectNames(
	String path,
	boolean keepPathPartBrackets = false
)
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: System.String<br />The full caex path.</dd><dt>keepPathPartBrackets (Optional)</dt><dd>Type: System.Boolean<br />`false` (default); if `true`, object names may be enclosed in square brackets</dd></dl>

#### Return Value
Type: IEnumerable(String)<br />IEnumerable<System.String>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />