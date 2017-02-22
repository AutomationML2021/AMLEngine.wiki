# ValidationElement.ValidateClassInstanceReference Method 
 

Validates the class instance reference.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool ValidateClassInstanceReference(
	string classReference,
	XmlElement instance,
	out string message
)
```

**VB**<br />
``` VB
Public Shared Function ValidateClassInstanceReference ( 
	classReference As String,
	instance As XmlElement,
	<OutAttribute> ByRef message As String
) As Boolean
```

**C++**<br />
``` C++
public:
static bool ValidateClassInstanceReference(
	String^ classReference, 
	XmlElement^ instance, 
	[OutAttribute] String^% message
)
```

**J#**<br />
``` J#
public static boolean ValidateClassInstanceReference(
	String classReference,
	XmlElement instance,
	/** @attribute OutAttribute */ /** @ref */String message
)
```


#### Parameters
&nbsp;<dl><dt>classReference</dt><dd>Type: System.String<br />The class reference.</dd><dt>instance</dt><dd>Type: System.Xml.XmlElement<br />The instance.</dd><dt>message</dt><dd>Type: System.String<br />The message.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if XXXX, `false` otherwise.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_ValidationElement">ValidationElement Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />