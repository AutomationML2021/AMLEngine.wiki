# ExternalizationExtensions.GetAllInternalElements Method (SystemUnitClassType)
 

Returns an Enumerable of all internal elements below a given system Unit Class element (recursive)

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<InternalElementType> GetAllInternalElements(
	this SystemUnitClassType systemUnitClass
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetAllInternalElements ( 
	systemUnitClass As SystemUnitClassType
) As IEnumerable(Of InternalElementType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<InternalElementType^>^ GetAllInternalElements(
	SystemUnitClassType^ systemUnitClass
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<InternalElementType> GetAllInternalElements(
	SystemUnitClassType systemUnitClass
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />Root IE</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>)<br />List of all IEs

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements">GetAllInternalElements Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />