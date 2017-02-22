# CAEXTables.InternalLinkReferencesOfElement Method 
 

Get all InternalLinks that reference the specified InternalElement or SystemUnitClass. The Method will block, if any update tasks are pending.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<InternalLinkType> InternalLinkReferencesOfElement(
	SystemUnitClassType systemUnitClass
)
```

**VB**<br />
``` VB
Public Function InternalLinkReferencesOfElement ( 
	systemUnitClass As SystemUnitClassType
) As IEnumerable(Of InternalLinkType)
```

**C++**<br />
``` C++
public:
IEnumerable<InternalLinkType^>^ InternalLinkReferencesOfElement(
	SystemUnitClassType^ systemUnitClass
)
```

**J#**<br />
``` J#
public IEnumerable<InternalLinkType> InternalLinkReferencesOfElement(
	SystemUnitClassType systemUnitClass
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The InternalElement or SystemUnitClass.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType</a>)<br />IEnumerable<InternalLinkType>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td /></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />