# IObjectWithAttributes.GetDerivedAttributes Method 
 

Obtain a list of attributes that are derived from base classes. The List will also contain the elements own attributes, if it is specified (default). ///

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
List<AttributeType> GetDerivedAttributes(
	bool includeOwn = true
)
```

**VB**<br />
``` VB
Function GetDerivedAttributes ( 
	Optional includeOwn As Boolean = true
) As List(Of AttributeType)
```

**C++**<br />
``` C++
List<AttributeType^>^ GetDerivedAttributes(
	bool includeOwn = true
)
```

**J#**<br />
``` J#
List<AttributeType> GetDerivedAttributes(
	boolean includeOwn = true
)
```


#### Parameters
&nbsp;<dl><dt>includeOwn (Optional)</dt><dd>Type: System.Boolean<br />if `true` includes the elements own attributes; otherwise not</dd></dl>

#### Return Value
Type: List(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>)<br />List<AttributeType>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_IObjectWithAttributes">IObjectWithAttributes Interface</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />