# CaexObjectComparer.DifferentAttributeTypes Method 
 

Get all AttributeType - Tuples and the Compare-Result from the Compare Result-Dictionary with an AttributeDiff-Flag

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<Tuple<AttributeType, AttributeType, CaexObjectComparerResult>> DifferentAttributeTypes()
```

**VB**<br />
``` VB
Public Shared Function DifferentAttributeTypes As IEnumerable(Of Tuple(Of AttributeType, AttributeType, CaexObjectComparerResult))
```

**C++**<br />
``` C++
public:
static IEnumerable<Tuple<AttributeType^, AttributeType^, CaexObjectComparerResult>^>^ DifferentAttributeTypes()
```

**J#**<br />
``` J#
public static IEnumerable<Tuple<AttributeType, AttributeType, CaexObjectComparerResult>> DifferentAttributeTypes()
```


#### Return Value
Type: IEnumerable(Tuple(<a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>, <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a>, <a href="T_AMLEngineExtensions_CaexObjectComparerResult">CaexObjectComparerResult</a>))<br />Enumerable with different CAEX-Elements of AttributeType, contained in the ComparerResult-Dictionary

## See Also


#### Reference
<a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />