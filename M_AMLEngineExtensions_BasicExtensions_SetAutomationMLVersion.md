# BasicExtensions.SetAutomationMLVersion Method 
 

Allows setting the AutomationML Version of CAEX-File. The version string is automatically be set by the AutomationML engine while creating a new CAEX document.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool SetAutomationMLVersion(
	this CAEXFileType caexFile,
	string newAutomationMLVersion
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SetAutomationMLVersion ( 
	caexFile As CAEXFileType,
	newAutomationMLVersion As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool SetAutomationMLVersion(
	CAEXFileType^ caexFile, 
	String^ newAutomationMLVersion
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean SetAutomationMLVersion(
	CAEXFileType caexFile,
	String newAutomationMLVersion
)
```


#### Parameters
&nbsp;<dl><dt>caexFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the CAEXFile</dd><dt>newAutomationMLVersion</dt><dd>Type: System.String<br />the new AutomationML version</dd></dl>

#### Return Value
Type: Boolean<br />true if succeeded, false in case of problems

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />