# AttributeType.TryGetDateTime Method 
 

Tries to parse the Attribute Value string as dateTime. This method uses the XmlConvert ToDateTime(String, XmlDateTimeSerializationMode) method.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetDateTime(
	XmlDateTimeSerializationMode dateTimeOption,
	out DateTime dateTimeValue
)
```

**VB**<br />
``` VB
Public Function TryGetDateTime ( 
	dateTimeOption As XmlDateTimeSerializationMode,
	<OutAttribute> ByRef dateTimeValue As DateTime
) As Boolean
```

**C++**<br />
``` C++
public:
bool TryGetDateTime(
	XmlDateTimeSerializationMode dateTimeOption, 
	[OutAttribute] DateTime% dateTimeValue
)
```

**J#**<br />
``` J#
public boolean TryGetDateTime(
	XmlDateTimeSerializationMode dateTimeOption,
	/** @attribute OutAttribute */ /** @ref */DateTime dateTimeValue
)
```


#### Parameters
&nbsp;<dl><dt>dateTimeOption</dt><dd>Type: System.Xml.XmlDateTimeSerializationMode<br />The date time option.</dd><dt>dateTimeValue</dt><dd>Type: System.DateTime<br />The DateTime value.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if success, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />