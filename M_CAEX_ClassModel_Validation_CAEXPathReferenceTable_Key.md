# CAEXPathReferenceTable.Key Method 
 

Gives the normalized Key for a CAEXPath, as it is used to access elements in the table.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public override string Key(
	string caexPath
)
```

**VB**<br />
``` VB
Public Overrides Function Key ( 
	caexPath As String
) As String
```

**C++**<br />
``` C++
public:
virtual String^ Key(
	String^ caexPath
) override
```

**J#**<br />
``` J#
public String Key(
	String caexPath
)
```


#### Parameters
&nbsp;<dl><dt>caexPath</dt><dd>Type: System.String<br />The CAEXPath, as it is stored in any attribute of a CAEX-Object (for example in the RefBaseSystemUnitPath-Attribute).</dd></dl>

#### Return Value
Type: String<br />The normalized key

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXPathReferenceTable">CAEXPathReferenceTable Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />