# AttributeType.XmlToClrType Method 
 

Gets the clr type for the specified xmlType. The Mapping is done according to <a href="https://msdn.microsoft.com/en-us/library/xa669bew(v=vs.110).aspx" target="_blank">Mapping XML Data Types to CLR Types</a>

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static Type XmlToClrType(
	string xmlType
)
```

**VB**<br />
``` VB
Public Shared Function XmlToClrType ( 
	xmlType As String
) As Type
```

**C++**<br />
``` C++
public:
static Type^ XmlToClrType(
	String^ xmlType
)
```

**J#**<br />
``` J#
public static Type XmlToClrType(
	String xmlType
)
```


#### Parameters
&nbsp;<dl><dt>xmlType</dt><dd>Type: System.String<br />Type of the XML.</dd></dl>

#### Return Value
Type: Type<br />Type.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />