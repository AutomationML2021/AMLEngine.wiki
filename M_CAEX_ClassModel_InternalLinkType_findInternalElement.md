# InternalLinkType.findInternalElement Method 
 

Resolve a reference to an InternalElement, starting at the <a href="M_CAEX_ClassModel_InternalLinkType_InternalLinkParent">InternalLinkParent()</a> and return the referenced element if found. Use FindFastByID for speed optimizations.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public SystemUnitClassType findInternalElement(
	string referenceGUID
)
```

**VB**<br />
``` VB
Public Function findInternalElement ( 
	referenceGUID As String
) As SystemUnitClassType
```

**C++**<br />
``` C++
public:
SystemUnitClassType^ findInternalElement(
	String^ referenceGUID
)
```

**J#**<br />
``` J#
public SystemUnitClassType findInternalElement(
	String referenceGUID
)
```


#### Parameters
&nbsp;<dl><dt>referenceGUID</dt><dd>Type: System.String<br />The GUID of the InternalElement</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a><br />The InternalElement with the specified GUID

## Remarks
If the CaexDocument tables are managed by the application <a href="P_CAEX_ClassModel_Validation_CAEXTables_ManagedByApplication">ManagedByApplication</a> the method uses the fast access methods of the tables.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />