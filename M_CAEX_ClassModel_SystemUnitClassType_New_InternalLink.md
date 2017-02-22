# SystemUnitClassType.New_InternalLink Method 
 

Inserts a new InternalLink as the first InternalLink if nothing else if explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InternalLinkType New_InternalLink(
	string name,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function New_InternalLink ( 
	name As String,
	Optional asFirst As Boolean = true
) As InternalLinkType
```

**C++**<br />
``` C++
public:
InternalLinkType^ New_InternalLink(
	String^ name, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public InternalLinkType New_InternalLink(
	String name,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: System.String<br />The name of the InternalLink</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if `true` insert at first InternalLink, otherwise at last InternalLink</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType</a><br />The new InternalLink element

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />