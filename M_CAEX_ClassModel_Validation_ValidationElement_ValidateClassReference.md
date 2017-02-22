# ValidationElement.ValidateClassReference Method 
 

Validates a class reference. It is checked, if the referenced class exists and if the new reference is without cycles

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool ValidateClassReference(
	string classReference,
	XmlElement element,
	out string message
)
```

**VB**<br />
``` VB
Public Shared Function ValidateClassReference ( 
	classReference As String,
	element As XmlElement,
	<OutAttribute> ByRef message As String
) As Boolean
```

**C++**<br />
``` C++
public:
static bool ValidateClassReference(
	String^ classReference, 
	XmlElement^ element, 
	[OutAttribute] String^% message
)
```

**J#**<br />
``` J#
public static boolean ValidateClassReference(
	String classReference,
	XmlElement element,
	/** @attribute OutAttribute */ /** @ref */String message
)
```


#### Parameters
&nbsp;<dl><dt>classReference</dt><dd>Type: System.String<br />The class reference.</dd><dt>element</dt><dd>Type: System.Xml.XmlElement<br />The element to which the class reference should be assigned.</dd><dt>message</dt><dd>Type: System.String<br />A message, notifiying the validation issue.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if the reference is valid, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />