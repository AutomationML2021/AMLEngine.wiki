# SystemUnitClassType.Insert_InternalLink Method 
 

Inserts the specified InternalLink as the first InternalLink if nothing else if explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public void Insert_InternalLink(
	InternalLinkType internalLinkElement,
	bool asFirst = true
)
```

**C++**<br />
``` C++
public:
void Insert_InternalLink(
	InternalLinkType^ internalLinkElement, 
	bool asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>internalLinkElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalLinkType">CAEX_ClassModel.InternalLinkType</a><br />The internal link element.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />Inserted at first position if set to `true`, otherwise appended at last position</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />