# AMLContainerExtension.Uris Method 
 

Returns an enumeration of all Uris, which are found in the specified document. This is a utility method to localize referenced files, which may be part of an AutomationML container. The Method uses the Tables of the CAEXDocument. Please ensure, that the tables are updated before you use this method.

**Namespace:**&nbsp;<a href="N_AML_Container">AML.Container</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<Uri> Uris(
	this CAEXDocument document
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Uris ( 
	document As CAEXDocument
) As IEnumerable(Of Uri)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<Uri^>^ Uris(
	CAEXDocument^ document
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<Uri> Uris(
	CAEXDocument document
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />The document.</dd></dl>

#### Return Value
Type: IEnumerable(Uri)<br />IEnumerable<Uri>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_Container_AMLContainerExtension">AMLContainerExtension Class</a><br /><a href="N_AML_Container">AML.Container Namespace</a><br />