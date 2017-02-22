# CAEXTypeDict.Item Property 
 

Gets or sets the value associated with the specified key.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public Type this[
	string caexTagName
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	caexTagName As String
) As Type
	Get
```

**C++**<br />
``` C++
public:
property Type^ default[String^ caexTagName] {
	Type^ get (String^ caexTagName);
}
```

**J#**<br />
``` J#
/** @property */
public Type get_Item(
	String caexTagName
)

```


#### Parameters
&nbsp;<dl><dt>caexTagName</dt><dd>Type: System.String<br />The key. The caexTagName is concatenated with the "Type" extension, to match a Type name of a CAEX Wrapper Class.</dd></dl>

#### Return Value
Type: Type<br />Type.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXTypeDict">CAEXTypeDict Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />