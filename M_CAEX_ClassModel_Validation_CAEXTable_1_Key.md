# CAEXTable(*T*).Key Method 
 

If the table is an ID - table the specified key might be any string representation representing a guid. To be able to access items in the table, the string-representation is first transformed to the guid and than the guid is converted to a normalized string representation which than is used as the key.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public virtual string Key(
	string key
)
```

**VB**<br />
``` VB
Public Overridable Function Key ( 
	key As String
) As String
```

**C++**<br />
``` C++
public:
virtual String^ Key(
	String^ key
)
```

**J#**<br />
``` J#
public String Key(
	String key
)
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.String<br />The key.</dd></dl>

#### Return Value
Type: String<br />System.String.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />