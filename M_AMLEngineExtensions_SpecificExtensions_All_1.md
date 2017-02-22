# SpecificExtensions.All Method (CAEXFileType.MemberElement_InterfaceClassLib)
 

provides the CAEXDocument.InterfaceClassLib as IEnumerable

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<InterfaceClassLibType> All(
	this CAEXFileType.MemberElement_InterfaceClassLib obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function All ( 
	obj As CAEXFileType.MemberElement_InterfaceClassLib
) As IEnumerable(Of InterfaceClassLibType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<InterfaceClassLibType^>^ All(
	CAEXFileType.MemberElement_InterfaceClassLib^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<InterfaceClassLibType> All(
	CAEXFileType.MemberElement_InterfaceClassLib obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_InterfaceClassLib">CAEX_ClassModel.CAEXFileType.MemberElement_InterfaceClassLib</a><br />the member element InterfaceClassLib, e.g. CAEXDocument.InterfaceClassLib</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_InterfaceClassLibType">InterfaceClassLibType</a>)<br />the IENumerable

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_InterfaceClassLib">CAEXFileType.MemberElement_InterfaceClassLib</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_SpecificExtensions_All">All Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />