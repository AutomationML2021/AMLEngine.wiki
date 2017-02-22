# SpecificExtensions.All Method (CAEXFileType.MemberElement_ExternalReference)
 

provides the CAEXDocument.ExternalReference as IEnumerable

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<ExternalReferenceType> All(
	this CAEXFileType.MemberElement_ExternalReference obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function All ( 
	obj As CAEXFileType.MemberElement_ExternalReference
) As IEnumerable(Of ExternalReferenceType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<ExternalReferenceType^>^ All(
	CAEXFileType.MemberElement_ExternalReference^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<ExternalReferenceType> All(
	CAEXFileType.MemberElement_ExternalReference obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_ExternalReference">CAEX_ClassModel.CAEXFileType.MemberElement_ExternalReference</a><br />the member element ExternalReference, e.g. CAEXDocument.ExternalReference</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_ExternalReferenceType">ExternalReferenceType</a>)<br />the IENumerable

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_ExternalReference">CAEXFileType.MemberElement_ExternalReference</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_SpecificExtensions_All">All Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />