# BasicExtensions.SetMetaObjectInformation Method (CAEXObject, MetaObjectInformation)
 

this method is a short version of the setMetaInformation for any caex object

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetMetaObjectInformation(
	this CAEXObject myCAEXObject,
	MetaObjectInformation m
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetMetaObjectInformation ( 
	myCAEXObject As CAEXObject,
	m As MetaObjectInformation
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void SetMetaObjectInformation(
	CAEXObject^ myCAEXObject, 
	MetaObjectInformation^ m
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static void SetMetaObjectInformation(
	CAEXObject myCAEXObject,
	MetaObjectInformation m
)
```


#### Parameters
&nbsp;<dl><dt>myCAEXObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />the CAEXObject</dd><dt>m</dt><dd>Type: <a href="T_AMLEngineExtensions_MetaObjectInformation">AMLEngineExtensions.MetaObjectInformation</a><br />the struct MetaObjectInformation</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_SetMetaObjectInformation">SetMetaObjectInformation Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation">BasicExtensions.GetMetaObjectInformation(CAEXObject)</a><br /><a href="M_AMLEngineExtensions_BasicExtensions_GetMetaObjectInformation_1">BasicExtensions.GetMetaObjectInformation(CAEXObject, String)</a><br />