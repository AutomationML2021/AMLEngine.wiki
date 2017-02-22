# SpecificExtensions.GetNewVersion Method 
 

returns the NewVersion of the current Revision object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetNewVersion(
	this RevisionType revision
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetNewVersion ( 
	revision As RevisionType
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetNewVersion(
	RevisionType^ revision
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetNewVersion(
	RevisionType revision
)
```


#### Parameters
&nbsp;<dl><dt>revision</dt><dd>Type: <a href="T_CAEX_ClassModel_RevisionType">CAEX_ClassModel.RevisionType</a><br />the Revision object</dd></dl>

#### Return Value
Type: String<br />the NewVersion value

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_RevisionType">RevisionType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />