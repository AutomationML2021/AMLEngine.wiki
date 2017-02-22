# BasicExtensions.SetMetaObjectInformation Method (CAEXObject, String, String, String)
 

this function sets the meta information to store tool specific object-IDs

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetMetaObjectInformation(
	this CAEXObject caexObject,
	string writerID,
	string writerProjectID,
	string writerObjectID
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetMetaObjectInformation ( 
	caexObject As CAEXObject,
	writerID As String,
	writerProjectID As String,
	writerObjectID As String
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void SetMetaObjectInformation(
	CAEXObject^ caexObject, 
	String^ writerID, 
	String^ writerProjectID, 
	String^ writerObjectID
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void SetMetaObjectInformation(
	CAEXObject caexObject,
	String writerID,
	String writerProjectID,
	String writerObjectID
)
```


#### Parameters
&nbsp;<dl><dt>caexObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the CAEXObject</dd><dt>writerID</dt><dd>Type: System.String<br />an ID of the writing tool</dd><dt>writerProjectID</dt><dd>Type: System.String<br />an ID of the writing project</dd><dt>writerObjectID</dt><dd>Type: System.String<br />an ID of the object</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">SetMetaObjectInformation Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">BasicExtensions.GetMetaObjectInformation(CAEXObject)</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation_1">BasicExtensions.GetMetaObjectInformation(CAEXObject, String)</a><br />