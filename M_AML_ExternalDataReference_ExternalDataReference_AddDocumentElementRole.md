# ExternalDataReference.AddDocumentElementRole Method 
 

Add a role reference to a external data role class or derived roleclass defined with the given roleclass path as a supported role class to the internal element. If the specified role class path can not be identified as a dreived role from the <a href="F_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClassPath">ExternalDataRoleClassPath</a> no role reference is added (returns false).

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool AddDocumentElementRole(
	this InternalElementType internalElement,
	string externalDataRoleClassPath
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddDocumentElementRole ( 
	internalElement As InternalElementType,
	externalDataRoleClassPath As String
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool AddDocumentElementRole(
	InternalElementType^ internalElement, 
	String^ externalDataRoleClassPath
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean AddDocumentElementRole(
	InternalElementType internalElement,
	String externalDataRoleClassPath
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The internalElement.</dd><dt>externalDataRoleClassPath</dt><dd>Type: System.String<br />path to the role class</dd></dl>

#### Return Value
Type: Boolean<br />true, if a supported role class with the defined path is added `false` if the role class is invalid

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />