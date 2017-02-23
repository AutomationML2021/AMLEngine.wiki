# AttributeType.TryGetDouble Method 
 

Tries to parse the Attribute Value string as double. This method uses the XmlConvert ToDouble(String) method and a fallback conversion, if the first conversion fails.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public bool TryGetDouble(
	out double doubleValue
)
```

**C++**<br />
``` C++
public:
bool TryGetDouble(
	[OutAttribute] double% doubleValue
)
```


#### Parameters
&nbsp;<dl><dt>doubleValue</dt><dd>Type: System.Double<br />The double value.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if success, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />