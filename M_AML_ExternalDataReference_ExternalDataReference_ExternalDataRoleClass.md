# ExternalDataReference.ExternalDataRoleClass Method (CAEXFileType)
 

Gets the ExternalData RoleClass from the AMLDocument.

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static RoleFamilyType ExternalDataRoleClass(
	this CAEXFileType myCaexFile
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ExternalDataRoleClass ( 
	myCaexFile As CAEXFileType
) As RoleFamilyType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static RoleFamilyType^ ExternalDataRoleClass(
	CAEXFileType^ myCaexFile
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static RoleFamilyType ExternalDataRoleClass(
	CAEXFileType myCaexFile
)
```


#### Parameters
&nbsp;<dl><dt>myCaexFile</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType">CAEX_ClassModel.CAEXFileType</a><br />The caex file of the AMLDocument.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType</a>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="Overload_AML_ExternalDataReference_ExternalDataReference_ExternalDataRoleClass">ExternalDataRoleClass Overload</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />