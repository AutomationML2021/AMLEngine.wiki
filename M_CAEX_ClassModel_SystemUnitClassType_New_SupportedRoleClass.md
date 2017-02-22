# SystemUnitClassType.New_SupportedRoleClass Method 
 

Inserts a new SupportedRoleClass as the first SupportedRoleClass if nothing else if explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public SupportedRoleClassType New_SupportedRoleClass(
	string referencedRoleClassPath,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function New_SupportedRoleClass ( 
	referencedRoleClassPath As String,
	Optional asFirst As Boolean = true
) As SupportedRoleClassType
```

**C++**<br />
``` C++
public:
SupportedRoleClassType^ New_SupportedRoleClass(
	String^ referencedRoleClassPath, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public SupportedRoleClassType New_SupportedRoleClass(
	String referencedRoleClassPath,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>referencedRoleClassPath</dt><dd>Type: System.String<br />The path to the role class that is referenced</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />Inserted at first position if set to `true`, otherwise appended at last position</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_SupportedRoleClassType">SupportedRoleClassType</a><br />The new SupportedRoleClass

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />