# InternalLinkType.CreateInternalLink Method 
 

Creates ExternalInterfaces and connects the newly created interfaces with an internal link. Only the SystemUnitClass-Elements which are parent to the ExternalInterfaces are required as arguments, all others are optional.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InternalLinkType CreateInternalLink(
	SystemUnitClassType ElementForExternalInterfaceASide,
	SystemUnitClassType ElementForExternalInterfaceBSide,
	SystemUnitClassType linkParent = null,
	InterfaceFamilyType InterfaceClassForExternalInterfaceASide = null,
	InterfaceFamilyType InterfaceClassForExternalInterfaceBSide = null,
	string NameForExternalInterfaceASide = "",
	string NameForExternalInterfaceBSide = "",
	string NameForInternalLink = ""
)
```

**VB**<br />
``` VB
Public Shared Function CreateInternalLink ( 
	ElementForExternalInterfaceASide As SystemUnitClassType,
	ElementForExternalInterfaceBSide As SystemUnitClassType,
	Optional linkParent As SystemUnitClassType = Nothing,
	Optional InterfaceClassForExternalInterfaceASide As InterfaceFamilyType = Nothing,
	Optional InterfaceClassForExternalInterfaceBSide As InterfaceFamilyType = Nothing,
	Optional NameForExternalInterfaceASide As String = "",
	Optional NameForExternalInterfaceBSide As String = "",
	Optional NameForInternalLink As String = ""
) As InternalLinkType
```

**C++**<br />
``` C++
public:
static InternalLinkType^ CreateInternalLink(
	SystemUnitClassType^ ElementForExternalInterfaceASide, 
	SystemUnitClassType^ ElementForExternalInterfaceBSide, 
	SystemUnitClassType^ linkParent = nullptr, 
	InterfaceFamilyType^ InterfaceClassForExternalInterfaceASide = nullptr, 
	InterfaceFamilyType^ InterfaceClassForExternalInterfaceBSide = nullptr, 
	String^ NameForExternalInterfaceASide = L"", 
	String^ NameForExternalInterfaceBSide = L"", 
	String^ NameForInternalLink = L""
)
```

**J#**<br />
``` J#
public static InternalLinkType CreateInternalLink(
	SystemUnitClassType ElementForExternalInterfaceASide,
	SystemUnitClassType ElementForExternalInterfaceBSide,
	SystemUnitClassType linkParent = null,
	InterfaceFamilyType InterfaceClassForExternalInterfaceASide = null,
	InterfaceFamilyType InterfaceClassForExternalInterfaceBSide = null,
	String NameForExternalInterfaceASide = "",
	String NameForExternalInterfaceBSide = "",
	String NameForInternalLink = ""
)
```


#### Parameters
&nbsp;<dl><dt>ElementForExternalInterfaceASide</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The element (SystemUnitClass or InternalElement) for external interface a side.</dd><dt>ElementForExternalInterfaceBSide</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The element (SystemUnitClass or InternalElement) for external interface b side.</dd><dt>linkParent (Optional)</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The link parent (SystemUnitClass or InternalElement). [optional]</dd><dt>InterfaceClassForExternalInterfaceASide (Optional)</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceFamilyType">CAEX_ClassModel.InterfaceFamilyType</a><br />The interface class for external interface a side. If no class is defined, the externalInterface is created without a class reference.</dd><dt>InterfaceClassForExternalInterfaceBSide (Optional)</dt><dd>Type: <a href="T_CAEX_ClassModel_InterfaceFamilyType">CAEX_ClassModel.InterfaceFamilyType</a><br />The interface class for external interface b side. If no class is defined, the externalInterface is created without a class reference.</dd><dt>NameForExternalInterfaceASide (Optional)</dt><dd>Type: System.String<br />The name for external interface a side. If no name is defined, the externalInterface is created with a generated name ("Interface+num").</dd><dt>NameForExternalInterfaceBSide (Optional)</dt><dd>Type: System.String<br />The name for external interface b side. If no name is defined, the externalInterface is created with a generated name ("Interface+num").</dd><dt>NameForInternalLink (Optional)</dt><dd>Type: System.String<br />The name for internal link. If no name is defined, the link is created with a generated name ("Link+num").</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType</a><br />the InternalLinkType.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>if ElementForExternalInterfaceASide or ElementForExternalInterfaceBSide is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />