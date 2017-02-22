# CAEXPathBuilder.CAEXPath Method (IEnumerable(XmlElement))
 

Builds the Reference-Path which includes all Names of CAEXObjects in the given list of elements.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string CAEXPath(
	IEnumerable<XmlElement> elements
)
```

**VB**<br />
``` VB
Public Shared Function CAEXPath ( 
	elements As IEnumerable(Of XmlElement)
) As String
```

**C++**<br />
``` C++
public:
static String^ CAEXPath(
	IEnumerable<XmlElement^>^ elements
)
```

**J#**<br />
``` J#
public static String CAEXPath(
	IEnumerable<XmlElement> elements
)
```


#### Parameters
&nbsp;<dl><dt>elements</dt><dd>Type: System.Collections.Generic.IEnumerable(XmlElement)<br />The CAEX-Element xml nodes.</dd></dl>

#### Return Value
Type: String<br />The CAEX Path for the elements

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXPathBuilder_CAEXPath">CAEXPath Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />