# SystemUnitClassType.AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects Method 
 

This Method assigns new GUIds to the SystemUnitClass and its subordinate Children, which have an ID. The References to the old IDs in Mirrors and InternalLinks are redirected to the new ID. If a Reference is not found in any of the subordinate Elements, the Reference will not be changed. This Method shall be called, if a Copy of the SystemUnitClass is done or the SystemUnitClass is Copied for Instantiation. When the Class is instantiated, other subordinate Child-SystemUnitClasses should be omitted from the Redirection. This is the default behavior, indicated with the Parameter 'includeSystemUnitClasses'.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects(
	bool includeSystemUnitClasses = false
)
```

**VB**<br />
``` VB
Public Sub AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects ( 
	Optional includeSystemUnitClasses As Boolean = false
)
```

**C++**<br />
``` C++
public:
void AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects(
	bool includeSystemUnitClasses = false
)
```

**J#**<br />
``` J#
public void AssignNewGUIDsAndRedirectExistingInternalLinksAndMirrorObjects(
	boolean includeSystemUnitClasses = false
)
```


#### Parameters
&nbsp;<dl><dt>includeSystemUnitClasses (Optional)</dt><dd>Type: System.Boolean<br />if set to `true` [include system unit classes].</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />