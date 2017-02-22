# SystemUnitClassType.New_InternalElement Method 
 

Adding a new InternalElement to this object. If not explicit defined, the InternalElement is added as first InternalElement.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InternalElementType New_InternalElement(
	string name,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function New_InternalElement ( 
	name As String,
	Optional asFirst As Boolean = true
) As InternalElementType
```

**C++**<br />
``` C++
public:
InternalElementType^ New_InternalElement(
	String^ name, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public InternalElementType New_InternalElement(
	String name,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: System.String<br />The name of the new InternalElement</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if `true` inserted as first InternalElement (default), otherwise as last</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />The new InternalElement

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />