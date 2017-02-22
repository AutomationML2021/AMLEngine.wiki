# SystemUnitClassType.Insert_ExternalInterface Method 
 

Inserting an ExternalInterface to this class. The Element is inserted at the first Element of any existing ExternalInterfaces if nothing else is explicit defined

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void Insert_ExternalInterface(
	InterfaceClassType interfaceElement,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Sub Insert_ExternalInterface ( 
	interfaceElement As InterfaceClassType,
	Optional asFirst As Boolean = true
)
```

**C++**<br />
``` C++
public:
virtual void Insert_ExternalInterface(
	InterfaceClassType^ interfaceElement, 
	bool asFirst = true
) sealed
```

**J#**<br />
``` J#
public final void Insert_ExternalInterface(
	InterfaceClassType interfaceElement,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>interfaceElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceClassType">CAEX_ClassModel.InterfaceClassType</a><br />The interface element.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />Explicit definition of Insertion asFirst (true) or asLast (false)</dd></dl>

#### Implements
<a href="M_CAEX_ClassModel_IObjectWithExternalInterface_Insert_ExternalInterface">IObjectWithExternalInterface.Insert_ExternalInterface(InterfaceClassType, Boolean)</a><br />

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />