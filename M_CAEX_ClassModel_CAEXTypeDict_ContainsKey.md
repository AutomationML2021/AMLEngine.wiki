# CAEXTypeDict.ContainsKey Method 
 

Determines whether the Dictionary contains the specified key.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsKey(
	string caexTagName
)
```

**VB**<br />
``` VB
Public Function ContainsKey ( 
	caexTagName As String
) As Boolean
```

**C++**<br />
``` C++
public:
bool ContainsKey(
	String^ caexTagName
)
```

**J#**<br />
``` J#
public boolean ContainsKey(
	String caexTagName
)
```


#### Parameters
&nbsp;<dl><dt>caexTagName</dt><dd>Type: System.String<br />The key to locate in the Dictionary. The caexTagName is concatenated with the "Type" extension, to match a Type name of a CAEX Wrapper Class.</dd></dl>

#### Return Value
Type: Boolean<br />true if the Dictionary contains an element with the specified key; otherwise, false.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXTypeDict">CAEXTypeDict Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />