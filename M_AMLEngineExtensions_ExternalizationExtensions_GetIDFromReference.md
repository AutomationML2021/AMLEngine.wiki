# ExternalizationExtensions.GetIDFromReference Method 
 

Get the ID part of a reference attribute.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetIDFromReference(
	string reference
)
```

**VB**<br />
``` VB
Public Shared Function GetIDFromReference ( 
	reference As String
) As String
```

**C++**<br />
``` C++
public:
static String^ GetIDFromReference(
	String^ reference
)
```

**J#**<br />
``` J#
public static String GetIDFromReference(
	String reference
)
```


#### Parameters
&nbsp;<dl><dt>reference</dt><dd>Type: System.String<br />the reference,e.g. "part@{123-123-123-123}:MyInterface"</dd></dl>

#### Return Value
Type: String<br />The id or an empty string

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />