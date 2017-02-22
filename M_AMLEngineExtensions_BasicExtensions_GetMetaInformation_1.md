# BasicExtensions.GetMetaInformation Method (CAEXFileType, String)
 

This function returns the MetaInformation corresponding to the writerID, otherwise null.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static MetaInformation GetMetaInformation(
	this CAEXFileType myCAEXFile,
	string writerID
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetMetaInformation ( 
	myCAEXFile As CAEXFileType,
	writerID As String
) As MetaInformation
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static MetaInformation^ GetMetaInformation(
	CAEXFileType^ myCAEXFile, 
	String^ writerID
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static MetaInformation GetMetaInformation(
	CAEXFileType myCAEXFile,
	String writerID
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />this CAEX file</dd><dt>writerID</dt><dd>Type: System.String<br />the writerID</dd></dl>

#### Return Value
Type: <a href="T_AMLEngineExtensions_MetaInformation">MetaInformation</a><br />This function returns the MetaInformation corresponding to the writerID, otherwise null.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_GetMetaInformation">GetMetaInformation Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />