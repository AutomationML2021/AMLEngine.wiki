# BasicExtensions.GetMetaObjectInformation Method (CAEXObject)
 

this methods returns the meta information out of an existing AutomationML file for an AutomationML Object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<MetaObjectInformation> GetMetaObjectInformation(
	this CAEXObject caexObject
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetMetaObjectInformation ( 
	caexObject As CAEXObject
) As IEnumerable(Of MetaObjectInformation)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<MetaObjectInformation^>^ GetMetaObjectInformation(
	CAEXObject^ caexObject
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<MetaObjectInformation> GetMetaObjectInformation(
	CAEXObject caexObject
)
```


#### Parameters
&nbsp;<dl><dt>caexObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the CAEX Object</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_AMLEngineExtensions_MetaObjectInformation">MetaObjectInformation</a>)<br />an enumerable of all meta information, or null if no meta information is existing

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">GetMetaObjectInformation Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">BasicExtensions.SetMetaObjectInformation(CAEXObject, MetaObjectInformation)</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation_1">BasicExtensions.SetMetaObjectInformation(CAEXObject, String, String, String)</a><br />