# CaexObjectComparer.InterfaceEquals Method 
 

Comparing Interfaces (Attributes and CAEXPath)

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CaexObjectComparerResult InterfaceEquals(
	this InterfaceClassType interfaceClass,
	InterfaceClassType compareWith,
	bool UseDictionary
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function InterfaceEquals ( 
	interfaceClass As InterfaceClassType,
	compareWith As InterfaceClassType,
	UseDictionary As Boolean
) As CaexObjectComparerResult
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CaexObjectComparerResult InterfaceEquals(
	InterfaceClassType^ interfaceClass, 
	InterfaceClassType^ compareWith, 
	bool UseDictionary
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CaexObjectComparerResult InterfaceEquals(
	InterfaceClassType interfaceClass,
	InterfaceClassType compareWith,
	boolean UseDictionary
)
```


#### Parameters
&nbsp;<dl><dt>interfaceClass</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />Original Interface Class</dd><dt>compareWith</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />Object for Comparison with Original</dd><dt>UseDictionary</dt><dd>Type: System.Boolean<br />true, if the Result should be saved in a dictionary for later evaluation</dd></dl>

#### Return Value
Type: <a href="T_AMLEngineExtensions_CaexObjectComparerResult">CaexObjectComparerResult</a><br />CaexObjectComparerResult.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />