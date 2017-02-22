# CAEXTable(*T*).CaexElement Method 
 

Gets the first CAEX-Element, associated with the specified key

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXBasicObject CaexElement(
	string Key
)
```

**VB**<br />
``` VB
Public Function CaexElement ( 
	Key As String
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
CAEXBasicObject^ CaexElement(
	String^ Key
)
```

**J#**<br />
``` J#
public CAEXBasicObject CaexElement(
	String Key
)
```


#### Parameters
&nbsp;<dl><dt>Key</dt><dd>Type: System.String<br />The key.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />the CAEX-Element as a CAEXBasicObject. The CAEXBasicObject is created with the <a href="M_CAEX_ClassModel_CAEXBasicObject_CreateCAEXWrapper">CreateCAEXWrapper(XmlNode)</a> Method.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />