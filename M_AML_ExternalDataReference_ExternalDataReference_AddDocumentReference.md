# ExternalDataReference.AddDocumentReference Method 
 

Adds a document with the specified external reference interface to the document element. If the given internal element is not a document element or the defined class path to the external reference interface is not derived from the standard base class no interface is added.

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InterfaceClassType AddDocumentReference(
	this InternalElementType documentElement,
	string referenceName,
	string externalDataReferenceInterfaceClassPath = "AutomationMLBPRInterfaceClassLib/ExternalDataReference"
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddDocumentReference ( 
	documentElement As InternalElementType,
	referenceName As String,
	Optional externalDataReferenceInterfaceClassPath As String = "AutomationMLBPRInterfaceClassLib/ExternalDataReference"
) As InterfaceClassType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InterfaceClassType^ AddDocumentReference(
	InternalElementType^ documentElement, 
	String^ referenceName, 
	String^ externalDataReferenceInterfaceClassPath = L"AutomationMLBPRInterfaceClassLib/ExternalDataReference"
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InterfaceClassType AddDocumentReference(
	InternalElementType documentElement,
	String referenceName,
	String externalDataReferenceInterfaceClassPath = "AutomationMLBPRInterfaceClassLib/ExternalDataReference"
)
```


#### Parameters
&nbsp;<dl><dt>documentElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The document element.</dd><dt>referenceName</dt><dd>Type: System.String<br />The name for the referencing interface.</dd><dt>externalDataReferenceInterfaceClassPath (Optional)</dt><dd>Type: System.String<br />The external data reference interface class path.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a><br />InterfaceClassType.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />