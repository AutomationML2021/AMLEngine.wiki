# AttributeType.GetDateTime Method 
 

Parse the Attribute Value string as dateTime. If the string can not be parsed, a format exception is returned. This method uses the XmlConvert ToDateTime(String, XmlDateTimeSerializationMode) method.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public DateTime GetDateTime(
	XmlDateTimeSerializationMode dateTimeOption
)
```

**VB**<br />
``` VB
Public Function GetDateTime ( 
	dateTimeOption As XmlDateTimeSerializationMode
) As DateTime
```

**C++**<br />
``` C++
public:
DateTime GetDateTime(
	XmlDateTimeSerializationMode dateTimeOption
)
```

**J#**<br />
``` J#
public DateTime GetDateTime(
	XmlDateTimeSerializationMode dateTimeOption
)
```


#### Parameters
&nbsp;<dl><dt>dateTimeOption</dt><dd>Type: System.Xml.XmlDateTimeSerializationMode<br />The date time option.</dd></dl>

#### Return Value
Type: DateTime<br />DateTime.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>FormatException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />