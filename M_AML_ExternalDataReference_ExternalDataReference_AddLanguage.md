# ExternalDataReference.AddLanguage Method 
 

Adds a language attribute to the internal element. If this is the first language attribute, a simple attribute is added. If this is not the first, a language attribute list is used. A former created simple attribute is transfered to a list item.

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void AddLanguage(
	this InternalElementType internalElement,
	string language
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub AddLanguage ( 
	internalElement As InternalElementType,
	language As String
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void AddLanguage(
	InternalElementType^ internalElement, 
	String^ language
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void AddLanguage(
	InternalElementType internalElement,
	String language
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The internal element.</dd><dt>language</dt><dd>Type: System.String<br />The language specification.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />