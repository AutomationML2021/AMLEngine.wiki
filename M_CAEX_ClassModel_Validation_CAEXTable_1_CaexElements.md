# CAEXTable(*T*).CaexElements Method 
 

Gets all CAEX-Elements, associated with the specified key

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXBasicObject> CaexElements(
	string Key
)
```

**VB**<br />
``` VB
Public Function CaexElements ( 
	Key As String
) As IEnumerable(Of CAEXBasicObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXBasicObject^>^ CaexElements(
	String^ Key
)
```

**J#**<br />
``` J#
public IEnumerable<CAEXBasicObject> CaexElements(
	String Key
)
```


#### Parameters
&nbsp;<dl><dt>Key</dt><dd>Type: System.String<br />The key.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />the CAEX-Elements as of Type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. The CAEXBasicObject is created with the <a href="M_CAEX_ClassModel_CAEXBasicObject_CreateCAEXWrapper">CreateCAEXWrapper(XmlNode)</a> Method.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTable_1">CAEXTable(T) Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />