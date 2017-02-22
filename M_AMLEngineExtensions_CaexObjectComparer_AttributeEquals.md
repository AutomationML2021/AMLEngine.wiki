# CaexObjectComparer.AttributeEquals Method 
 

Compare two Attribute Types (CAEXPath, AttributeDataType, AttributeUnit, AttributeValue, Nested Attributes)

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CaexObjectComparerResult AttributeEquals(
	this AttributeType attribute,
	AttributeType compareWith,
	bool UseDictionary
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AttributeEquals ( 
	attribute As AttributeType,
	compareWith As AttributeType,
	UseDictionary As Boolean
) As CaexObjectComparerResult
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CaexObjectComparerResult AttributeEquals(
	AttributeType^ attribute, 
	AttributeType^ compareWith, 
	bool UseDictionary
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CaexObjectComparerResult AttributeEquals(
	AttributeType attribute,
	AttributeType compareWith,
	boolean UseDictionary
)
```


#### Parameters
&nbsp;<dl><dt>attribute</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />The Original Attribute Type</dd><dt>compareWith</dt><dd>Type: <a href="T_CAEX_ClassModel_AttributeType">CAEX_ClassModel.AttributeType</a><br />Object for Comparison with Original</dd><dt>UseDictionary</dt><dd>Type: System.Boolean<br />true, if the Result should be saved in a dictionary for later evaluation</dd></dl>

#### Return Value
Type: <a href="T_AMLEngineExtensions_CaexObjectComparerResult">CaexObjectComparerResult</a><br />CaexObjectComparerResult.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />