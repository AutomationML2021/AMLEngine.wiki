# CAEXTable(*T*).TryGetValue Method 
 

Overrides base method to get the elements related to the key.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	string Key,
	out ElementCollection<T> elements
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	Key As String,
	<OutAttribute> ByRef elements As ElementCollection(Of T)
) As Boolean
```

**C++**<br />
``` C++
public:
bool TryGetValue(
	String^ Key, 
	[OutAttribute] ElementCollection<T>^% elements
)
```

**J#**<br />
``` J#
public boolean TryGetValue(
	String Key,
	/** @attribute OutAttribute */ /** @ref */ElementCollection<T> elements
)
```


#### Parameters
&nbsp;<dl><dt>Key</dt><dd>Type: System.String<br />The key.</dd><dt>elements</dt><dd>Type: <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">CAEX_ClassModel.Validation.ElementCollection</a>(<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">*T*</a>)<br />The elements.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if XXXX, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />