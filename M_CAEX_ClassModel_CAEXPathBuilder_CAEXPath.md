# CAEXPathBuilder.CAEXPath Method (IEnumerable(CAEXObject))
 

Builds the Reference-Path which includes all Names of CAEXObjects in the given list of elements

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string CAEXPath(
	IEnumerable<CAEXObject> elements
)
```

**VB**<br />
``` VB
Public Shared Function CAEXPath ( 
	elements As IEnumerable(Of CAEXObject)
) As String
```

**C++**<br />
``` C++
public:
static String^ CAEXPath(
	IEnumerable<CAEXObject^>^ elements
)
```

**J#**<br />
``` J#
public static String CAEXPath(
	IEnumerable<CAEXObject> elements
)
```


#### Parameters
&nbsp;<dl><dt>elements</dt><dd>Type: System.Collections.Generic.IEnumerable(<a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>)<br />The CAEX-Elements.</dd></dl>

#### Return Value
Type: String<br />The CAEX Path for the elements

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXPathBuilder_CAEXPath">CAEXPath Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />