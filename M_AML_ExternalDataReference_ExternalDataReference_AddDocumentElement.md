# ExternalDataReference.AddDocumentElement Method 
 

Adds a document element to the defined internalElement. A Document Element is semanticaly described with an attached role defined withe the base role class <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> or a derived role class. If no roleclass path is given as a parameter the default is used. If the specified role class path can not be identified as a dreived role from the <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> no document element is added (returns null).

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InternalElementType AddDocumentElement(
	this SystemUnitClassType internalElement,
	string name,
	string externalDataRoleClassPath = "AutomationMLBPRRoleClassLib/ExternalData"
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddDocumentElement ( 
	internalElement As SystemUnitClassType,
	name As String,
	Optional externalDataRoleClassPath As String = "AutomationMLBPRRoleClassLib/ExternalData"
) As InternalElementType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InternalElementType^ AddDocumentElement(
	SystemUnitClassType^ internalElement, 
	String^ name, 
	String^ externalDataRoleClassPath = L"AutomationMLBPRRoleClassLib/ExternalData"
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InternalElementType AddDocumentElement(
	SystemUnitClassType internalElement,
	String name,
	String externalDataRoleClassPath = "AutomationMLBPRRoleClassLib/ExternalData"
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The internalElement.</dd><dt>name</dt><dd>Type: System.String<br />The name of the document element.</dd><dt>externalDataRoleClassPath (Optional)</dt><dd>Type: System.String<br />The Role class path to a role class, derived from the ExternalData Role Class <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a></dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />created InternalElementType document element or `null` if the role class is invalid

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />