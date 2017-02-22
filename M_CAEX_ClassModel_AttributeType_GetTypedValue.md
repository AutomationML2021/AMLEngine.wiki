# AttributeType.GetTypedValue Method 
 

Parse the Attribute Value string with the information, given in the <a href="F_CAEX_ClassModel_AttributeType_AttributeDataType">AttributeDataType</a>. If no Datatype is defined, the value string is returned. If a Datatype is defined, visit <a href="http://docstore.mik.ua/orelly/xml/schema/ch04_01.htm" target="_blank">XML Datatypes</a> for a description of type conversion behavior. As an example, for all DataTypes, which are converted to the .net String Type (xs:string, xs:normalizedString, etc..) whitespace replacement is performed, according to the restrictions defined by the AttributeDataType. For xs:ENTITIES, xs:IDREFS and xs:NMTOKENS the attribute value is converted to a whitespace-separated list of strings with the naming restricton of the base type.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public Object GetTypedValue()
```

**VB**<br />
``` VB
Public Function GetTypedValue As Object
```

**C++**<br />
``` C++
public:
Object^ GetTypedValue()
```

**J#**<br />
``` J#
public Object GetTypedValue()
```


#### Return Value
Type: Object<br />System.Object.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />