# AttributeType.AttributePath Property 
 

Gets the Attribute Path. For Nested Attributes the Path is a concatenation of all Attribute names of the ancestor attributes separated with a dot. For Root Attributes, the Path is identical to the Attribute name.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public string AttributePath { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AttributePath As String
	Get
```

**C++**<br />
``` C++
public:
property String^ AttributePath {
	String^ get ();
}
```

**J#**<br />
``` J#
/** @property */
public String get_AttributePath()

```


#### Return Value
Type: String<br />System.String.

## Remarks
The AttributePath is not the same as the CAEXPath. The CaexPath is the full path which is build, starting at the the library containing the attribute. The AttributePath is a part of the CAEXPath (the ending part).

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />