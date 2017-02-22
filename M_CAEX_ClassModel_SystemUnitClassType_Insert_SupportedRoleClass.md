# SystemUnitClassType.Insert_SupportedRoleClass Method 
 

Inserts the SupportedRoleClass as the first SupportedRoleClass if nothing else if explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void Insert_SupportedRoleClass(
	SupportedRoleClassType supportedRoleClassElement,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Sub Insert_SupportedRoleClass ( 
	supportedRoleClassElement As SupportedRoleClassType,
	Optional asFirst As Boolean = true
)
```

**C++**<br />
``` C++
public:
void Insert_SupportedRoleClass(
	SupportedRoleClassType^ supportedRoleClassElement, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public void Insert_SupportedRoleClass(
	SupportedRoleClassType supportedRoleClassElement,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>supportedRoleClassElement</dt><dd>Type: <a href="T_CAEX_ClassModel_SupportedRoleClassType">CAEX_ClassModel.SupportedRoleClassType</a><br />The supported role class element.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />Inserted at first position if set to `true`, otherwise appended at last position</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />