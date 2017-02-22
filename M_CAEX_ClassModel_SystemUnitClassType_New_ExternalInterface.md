# SystemUnitClassType.New_ExternalInterface Method 
 

Adding a new ExternalInterface instance to this object. The New External Interface is inserted as the first ExternalInterface of any existing Interfaces if nothing else is explicit defined.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InterfaceClassType New_ExternalInterface(
	string name,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function New_ExternalInterface ( 
	name As String,
	Optional asFirst As Boolean = true
) As InterfaceClassType
```

**C++**<br />
``` C++
public:
InterfaceClassType^ New_ExternalInterface(
	String^ name, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
public InterfaceClassType New_ExternalInterface(
	String name,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: System.String<br />The name of the new ExternalInterface</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />If set to true, the interface is insert at first, otherwise at last Interface.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InterfaceClassType">InterfaceClassType</a><br />The new ExternalInterface

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />