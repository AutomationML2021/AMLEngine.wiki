# SpecificExtensions.SetOldVersion Method 
 

Sets the OldVersion of the current Revision object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetOldVersion(
	this RevisionType revision,
	string s
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetOldVersion ( 
	revision As RevisionType,
	s As String
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void SetOldVersion(
	RevisionType^ revision, 
	String^ s
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void SetOldVersion(
	RevisionType revision,
	String s
)
```


#### Parameters
&nbsp;<dl><dt>revision</dt><dd>Type: <a href="T_CAEX_ClassModel_RevisionType">CAEX_ClassModel.RevisionType</a><br />the Revision object</dd><dt>s</dt><dd>Type: System.String<br />the OldVersion string</dd></dl>

#### Return Value
Type: <br />the OldVersion value

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_RevisionType">RevisionType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />