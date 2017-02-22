# CAEXTables.ReferencesWithAlias Method 
 

returns all References which use the specified referenceAttribute and contain the specified alias in the referenced path value of this attribute

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<ReferenceElement> ReferencesWithAlias(
	string alias,
	string referenceAttribute
)
```

**VB**<br />
``` VB
Public Function ReferencesWithAlias ( 
	alias As String,
	referenceAttribute As String
) As IEnumerable(Of ReferenceElement)
```

**C++**<br />
``` C++
public:
IEnumerable<ReferenceElement^>^ ReferencesWithAlias(
	String^ alias, 
	String^ referenceAttribute
)
```

**J#**<br />
``` J#
public IEnumerable<ReferenceElement> ReferencesWithAlias(
	String alias,
	String referenceAttribute
)
```


#### Parameters
&nbsp;<dl><dt>alias</dt><dd>Type: System.String<br />The alias.</dd><dt>referenceAttribute</dt><dd>Type: System.String<br />The reference attribute.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_Validation_ReferenceElement">ReferenceElement</a>)<br />IEnumerable<ReferenceElement>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />