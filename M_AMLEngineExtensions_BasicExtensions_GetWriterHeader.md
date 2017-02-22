# BasicExtensions.GetWriterHeader Method 
 

This methods returns an Enumeration of all "WriterHeader" meta information out of an existing AutomationML file.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<anyType> GetWriterHeader(
	this CAEXFileType myCAEXFile
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetWriterHeader ( 
	myCAEXFile As CAEXFileType
) As IEnumerable(Of anyType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<anyType^>^ GetWriterHeader(
	CAEXFileType^ myCAEXFile
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<anyType> GetWriterHeader(
	CAEXFileType myCAEXFile
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />the CAEX file</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_xs_anyType">anyType</a>)<br />Enumerable with element containing all meta information, or null if no meta information is existing

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />