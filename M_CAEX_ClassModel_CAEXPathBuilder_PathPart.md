# CAEXPathBuilder.PathPart Method 
 

Builds the Path Part for any CAEXObject, which may be part of a CAEX Path. The Path Part is build from the object Names and the Part - Syntax, according to chapter 2.8 of the CAEX guide: If defined separators are potentially a valid part of object names, the following syntax shall be used: all path elements shall be separated by square brackets “[“ name “]”. This allows for using the original names and the defined separators at the same time. If the conflict case arises that the described brackets are part of object names, the brackets in the object name shall be escaped by means of common XML escape-sequences. If a name contains any Path part - Separator like '[' or ]' this character will be escaped with '\'.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static string PathPart(
	CAEXObject element,
	bool UseId = false
)
```

**VB**<br />
``` VB
Public Shared Function PathPart ( 
	element As CAEXObject,
	Optional UseId As Boolean = false
) As String
```

**C++**<br />
``` C++
public:
static String^ PathPart(
	CAEXObject^ element, 
	bool UseId = false
)
```

**J#**<br />
``` J#
public static String PathPart(
	CAEXObject element,
	boolean UseId = false
)
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />The CAEX element which should be part of the Path.</dd><dt>UseId (Optional)</dt><dd>Type: System.Boolean<br />if true, the path part is build with the ID-Attribute</dd></dl>

#### Return Value
Type: String<br />The Element Representation in the CAEX Path

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />