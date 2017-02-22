# MappingExtension.FindCaexObjectByName Method 
 

Find a Caex-Object by Name in the provided Collection of CAEXObjects

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXObject FindCaexObjectByName(
	this IEnumerable caexObjectCollection,
	string name
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindCaexObjectByName ( 
	caexObjectCollection As IEnumerable,
	name As String
) As CAEXObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXObject^ FindCaexObjectByName(
	IEnumerable^ caexObjectCollection, 
	String^ name
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXObject FindCaexObjectByName(
	IEnumerable caexObjectCollection,
	String name
)
```


#### Parameters
&nbsp;<dl><dt>caexObjectCollection</dt><dd>Type: System.Collections.IEnumerable<br />The caex object collection.</dd><dt>name</dt><dd>Type: System.String<br />The name.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a><br />The System.Boolean.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>Value of input parameter name should not be null or empty</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_MappingExtension">MappingExtension Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />