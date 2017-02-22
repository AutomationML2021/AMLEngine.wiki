# AttributeType.GetDouble Method 
 

Parse the Attribute Value string as double. If the string can not be parsed, a format exception is returned. This method uses the XmlConvert ToDouble(String) method and a fallback conversion, if the first conversion fails.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public double GetDouble()
```

**VB**<br />
``` VB
Public Function GetDouble As Double
```

**C++**<br />
``` C++
public:
double GetDouble()
```

**J#**<br />
``` J#
public double GetDouble()
```


#### Return Value
Type: Double<br />Double.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>FormatException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />