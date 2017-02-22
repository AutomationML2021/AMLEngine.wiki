# ElementCollection(*T*).Remove Method 
 

Removes the first occurrence of a specific object from the ICollection(T).

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool Remove(
	T item
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	item As T
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Remove(
	T item
) sealed
```

**J#**<br />
``` J#
public final boolean Remove(
	T item
)
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_CAEX_ClassModel_Validation_ElementCollection_1">*T*</a><br />The object to remove from the ICollection(T).</dd></dl>

#### Return Value
Type: Boolean<br />true if item was successfully removed from the ICollection(T); otherwise, false. This method also returns false if item is not found in the original ICollection(T).

#### Implements
ICollection(T).Remove(T)<br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_ElementCollection_1">ElementCollection(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />