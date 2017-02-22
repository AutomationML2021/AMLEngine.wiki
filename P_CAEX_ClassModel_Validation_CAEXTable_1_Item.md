# CAEXTable(*T*).Item Property 
 

Gets or sets the <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection(T)</a> with the specified key.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public ElementCollection<T> this[
	string Key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	Key As String
) As ElementCollection(Of T)
	Get
	Set
```

**C++**<br />
``` C++
public:
property ElementCollection<T>^ default[String^ Key] {
	ElementCollection<T>^ get (String^ Key);
	void set (String^ Key, ElementCollection<T>^ value);
}
```

**J#**<br />
``` J#
/** @property */
public ElementCollection<T> get_Item(
	String Key
)
/** @property */
public void set_Item(ElementCollection<T> value)

```


#### Parameters
&nbsp;<dl><dt>Key</dt><dd>Type: System.String<br />The key.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection</a>(<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">*T*</a>)<br />ElementCollection<T>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />