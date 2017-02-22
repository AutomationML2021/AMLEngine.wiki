# CAEXPathBuilder.AliasFromReference Method 
 

gets the Alias Name from a reference. If the Reference is not a reference with an alias, the return value is string.Empty.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string AliasFromReference(
	string ClassReference
)
```

**VB**<br />
``` VB
Public Shared Function AliasFromReference ( 
	ClassReference As String
) As String
```

**C++**<br />
``` C++
public:
static String^ AliasFromReference(
	String^ ClassReference
)
```

**J#**<br />
``` J#
public static String AliasFromReference(
	String ClassReference
)
```


#### Parameters
&nbsp;<dl><dt>ClassReference</dt><dd>Type: System.String<br />The class reference.</dd></dl>

#### Return Value
Type: String<br />The Alias Name without the Ending AliasSeparator or string.empty

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />