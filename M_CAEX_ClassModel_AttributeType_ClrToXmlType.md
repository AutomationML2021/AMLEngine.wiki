# AttributeType.ClrToXmlType Method 
 

Gets the xmlType type for the specified clr type. The Mapping is done according to <a href="https://msdn.microsoft.com/en-us/library/xa669bew(v=vs.110).aspx" target="_blank">Mapping XML Data Types to CLR Types.</a> This reverse mapping is not unambiguous. If more than one mapping is possible, the most common used description is generated. If No mapping is defined the 'xs:string' is used.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string ClrToXmlType(
	Type clrType
)
```

**VB**<br />
``` VB
Public Shared Function ClrToXmlType ( 
	clrType As Type
) As String
```

**C++**<br />
``` C++
public:
static String^ ClrToXmlType(
	Type^ clrType
)
```

**J#**<br />
``` J#
public static String ClrToXmlType(
	Type clrType
)
```


#### Parameters
&nbsp;<dl><dt>clrType</dt><dd>Type: System.Type<br />.Net data Type.</dd></dl>

#### Return Value
Type: String<br />System.String.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />