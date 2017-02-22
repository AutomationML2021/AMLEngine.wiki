# CAEXTypeDict.TryGetValue Method 
 

Tries to get the value.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	string caexTagName,
	out Type t
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	caexTagName As String,
	<OutAttribute> ByRef t As Type
) As Boolean
```

**C++**<br />
``` C++
public:
bool TryGetValue(
	String^ caexTagName, 
	[OutAttribute] Type^% t
)
```

**J#**<br />
``` J#
public boolean TryGetValue(
	String caexTagName,
	/** @attribute OutAttribute */ /** @ref */Type t
)
```


#### Parameters
&nbsp;<dl><dt>caexTagName</dt><dd>Type: System.String<br />Name of the caex tag.</dd><dt>t</dt><dd>Type: System.Type<br />The type.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if type is registered, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXTypeDict">CAEXTypeDict Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />