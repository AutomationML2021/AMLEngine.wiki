# ExternalDataReference.GetLanguages Method 
 

Gets the languages, defined for the document element. If the given internal element is not a document element, the collection is empty.

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> GetLanguages(
	this InternalElementType documentElement
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetLanguages ( 
	documentElement As InternalElementType
) As IEnumerable(Of String)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<String^>^ GetLanguages(
	InternalElementType^ documentElement
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<String> GetLanguages(
	InternalElementType documentElement
)
```


#### Parameters
&nbsp;<dl><dt>documentElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The document element.</dd></dl>

#### Return Value
Type: IEnumerable(String)<br />IEnumerable<System.String>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />