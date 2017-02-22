# InternalLinkType.New_InternalLink Method 
 

Creates a new internal link between the defined Classes and Interfaces if the Classes have a Common Class. The InternalLink is added as the first InternalLink if nothing else is explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InternalLinkType New_InternalLink(
	SystemUnitClassType AClass,
	InterfaceClassType AInterface,
	SystemUnitClassType BClass,
	InterfaceClassType BInterface,
	string name,
	bool asFirst = true,
	SystemUnitClassType linkParent = null
)
```

**VB**<br />
``` VB
Public Shared Function New_InternalLink ( 
	AClass As SystemUnitClassType,
	AInterface As InterfaceClassType,
	BClass As SystemUnitClassType,
	BInterface As InterfaceClassType,
	name As String,
	Optional asFirst As Boolean = true,
	Optional linkParent As SystemUnitClassType = Nothing
) As InternalLinkType
```

**C++**<br />
``` C++
public:
static InternalLinkType^ New_InternalLink(
	SystemUnitClassType^ AClass, 
	InterfaceClassType^ AInterface, 
	SystemUnitClassType^ BClass, 
	InterfaceClassType^ BInterface, 
	String^ name, 
	bool asFirst = true, 
	SystemUnitClassType^ linkParent = nullptr
)
```

**J#**<br />
``` J#
public static InternalLinkType New_InternalLink(
	SystemUnitClassType AClass,
	InterfaceClassType AInterface,
	SystemUnitClassType BClass,
	InterfaceClassType BInterface,
	String name,
	boolean asFirst = true,
	SystemUnitClassType linkParent = null
)
```


#### Parameters
&nbsp;<dl><dt>AClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />a class.</dd><dt>AInterface</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />a interface.</dd><dt>BClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The b class.</dd><dt>BInterface</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The b interface.</dd><dt>name</dt><dd>Type: System.String<br />The name.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />If `true`, the link is added as the first link, otherwise as the last</dd><dt>linkParent (Optional)</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The link parent (SystemUnitClass or InternalElement). [optional]</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType</a><br />InternalLinkType.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />