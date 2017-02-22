# SpecificExtensions.GetValue Method (RevisionType.MemberElement_OldVersion)
 

returns the OldVersion.value of the provided revision object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetValue(
	this RevisionType.MemberElement_OldVersion obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetValue ( 
	obj As RevisionType.MemberElement_OldVersion
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ GetValue(
	RevisionType.MemberElement_OldVersion^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static String GetValue(
	RevisionType.MemberElement_OldVersion obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_RevisionType_MemberElement_OldVersion">CAEX_ClassModel.RevisionType.MemberElement_OldVersion</a><br />the OldVersion object</dd></dl>

#### Return Value
Type: String<br />the value of the old version, "" if not found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_RevisionType_MemberElement_OldVersion">RevisionType.MemberElement_OldVersion</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_SpecificExtensions_GetValue">GetValue Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />