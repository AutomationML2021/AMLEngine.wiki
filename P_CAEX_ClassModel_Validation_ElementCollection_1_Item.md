# ElementCollection(*T*).Item Property 
 

Gets or sets the element at the specified index.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public T this[
	int index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As Integer
) As T
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property T default[int index] {
	T get (int index) sealed;
	void set (int index, T value) sealed;
}
```

**J#**<br />
``` J#
/** @property */
public final T get_Item(
	int index
)
/** @property */
public final void set_Item(T value)

```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: System.Int32<br />The index.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">*T*</a><br />T.

#### Implements
IList(T).Item(Int32)<br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>NotImplementedException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />