# BasicExtensions.SetMetaInformation Method (CAEXFileType, String, String, String, String, String, String, String, String, String)
 

This function sets the meta information required from AutomationML standard. If meta information about the same writerID already exists, this meta information is replaced. These information comprise source information about the AutomationML file.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetMetaInformation(
	this CAEXFileType myCAEXFile,
	string writerName,
	string writerID,
	string writerVendor,
	string writerVendorURL,
	string writerVersion,
	string writerRelease,
	string LastWritingDateTime,
	string writerProjectTitle,
	string writerProjectID
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetMetaInformation ( 
	myCAEXFile As CAEXFileType,
	writerName As String,
	writerID As String,
	writerVendor As String,
	writerVendorURL As String,
	writerVersion As String,
	writerRelease As String,
	LastWritingDateTime As String,
	writerProjectTitle As String,
	writerProjectID As String
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void SetMetaInformation(
	CAEXFileType^ myCAEXFile, 
	String^ writerName, 
	String^ writerID, 
	String^ writerVendor, 
	String^ writerVendorURL, 
	String^ writerVersion, 
	String^ writerRelease, 
	String^ LastWritingDateTime, 
	String^ writerProjectTitle, 
	String^ writerProjectID
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void SetMetaInformation(
	CAEXFileType myCAEXFile,
	String writerName,
	String writerID,
	String writerVendor,
	String writerVendorURL,
	String writerVersion,
	String writerRelease,
	String LastWritingDateTime,
	String writerProjectTitle,
	String writerProjectID
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the CAEXFile</dd><dt>writerName</dt><dd>Type: System.String<br />the name of the writing tool</dd><dt>writerID</dt><dd>Type: System.String<br />an ID of the writing tool</dd><dt>writerVendor</dt><dd>Type: System.String<br />the tool vendors name</dd><dt>writerVendorURL</dt><dd>Type: System.String<br />the tools vendors URL</dd><dt>writerVersion</dt><dd>Type: System.String<br />the version of the writing tool</dd><dt>writerRelease</dt><dd>Type: System.String<br />the release number of the writing tool</dd><dt>LastWritingDateTime</dt><dd>Type: System.String<br />the date of the last writing time</dd><dt>writerProjectTitle</dt><dd>Type: System.String<br />the title of the written project</dd><dt>writerProjectID</dt><dd>Type: System.String<br />an ID of the written project</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_SetMetaInformation">SetMetaInformation Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />