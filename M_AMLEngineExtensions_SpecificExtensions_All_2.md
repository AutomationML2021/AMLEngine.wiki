# SpecificExtensions.All Method (CAEXFileType.MemberElement_RoleClassLib)
 

provides the CAEXDocument.RoleClassLib as IEnumerable

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<RoleClassLibType> All(
	this CAEXFileType.MemberElement_RoleClassLib obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function All ( 
	obj As CAEXFileType.MemberElement_RoleClassLib
) As IEnumerable(Of RoleClassLibType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<RoleClassLibType^>^ All(
	CAEXFileType.MemberElement_RoleClassLib^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<RoleClassLibType> All(
	CAEXFileType.MemberElement_RoleClassLib obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_RoleClassLib">CAEX_ClassModel.CAEXFileType.MemberElement_RoleClassLib</a><br />the member element RoleClassLib, e.g. CAEXDocument.RoleClassLib</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_RoleClassLibType">RoleClassLibType</a>)<br />the IENumerable

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_RoleClassLib">CAEXFileType.MemberElement_RoleClassLib</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_SpecificExtensions_All">All Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />