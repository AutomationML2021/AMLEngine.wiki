# CAEXTables.AttributesWithRefUriTable Property 
 

Gets the table which contains all attributes with external references. Attributes are listed, if the AttributeDataType is xs:anyURI and the value is not null or empty. The Table uses the attribute value as key.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXTable<XmlElement> AttributesWithRefUriTable { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AttributesWithRefUriTable As CAEXTable(Of XmlElement)
	Get
```

**C++**<br />
``` C++
public:
property CAEXTable<XmlElement^>^ AttributesWithRefUriTable {
	CAEXTable<XmlElement^>^ get ();
}
```

**J#**<br />
``` J#
/** @property */
public CAEXTable<XmlElement> get_AttributesWithRefUriTable()

```


#### Property Value
Type: <a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable</a>(XmlElement)<br />The attributes with external reference table.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />