# BasicExtensions.ReplaceMetaInformation Method 
 

This function replaces any existing meta information corresponding to the identical oldWriterID with the new meta information defined in the newMetainformation

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool ReplaceMetaInformation(
	this CAEXFileType myCAEXFile,
	string oldWriterID,
	MetaInformation newMetainformation
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ReplaceMetaInformation ( 
	myCAEXFile As CAEXFileType,
	oldWriterID As String,
	newMetainformation As MetaInformation
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool ReplaceMetaInformation(
	CAEXFileType^ myCAEXFile, 
	String^ oldWriterID, 
	MetaInformation^ newMetainformation
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean ReplaceMetaInformation(
	CAEXFileType myCAEXFile,
	String oldWriterID,
	MetaInformation newMetainformation
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />My caex file.</dd><dt>oldWriterID</dt><dd>Type: System.String<br />writerID of the old meta information</dd><dt>newMetainformation</dt><dd>Type: <a href="T_AMLEngineExtensions_MetaInformation">AMLEngineExtensions.MetaInformation</a><br />substitute for the old version of meta information</dd></dl>

#### Return Value
Type: Boolean<br />true if succeded, false if meta information about the oldWriterID is not found

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />