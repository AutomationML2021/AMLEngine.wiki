# CAEXBasicObject.getReferencedSystemUnitClass Method 
 

Getting a referenced SystemUnitClass. Use FindFastByPath for speed optimizations.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public SystemUnitFamilyType getReferencedSystemUnitClass(
	string systemUnitClassReference
)
```

**VB**<br />
``` VB
Public Function getReferencedSystemUnitClass ( 
	systemUnitClassReference As String
) As SystemUnitFamilyType
```

**C++**<br />
``` C++
public:
SystemUnitFamilyType^ getReferencedSystemUnitClass(
	String^ systemUnitClassReference
)
```

**J#**<br />
``` J#
public SystemUnitFamilyType getReferencedSystemUnitClass(
	String systemUnitClassReference
)
```


#### Parameters
&nbsp;<dl><dt>systemUnitClassReference</dt><dd>Type: System.String<br />Full path to a SystemUnitClass</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_SystemUnitFamilyType">SystemUnitFamilyType</a><br />The referenced SystemUnitClass

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />