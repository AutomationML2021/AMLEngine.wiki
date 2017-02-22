# InternalElementType.CreateSystemUnitClass Method 
 

Creates a SystemUnitClass from an InternalElement. Some Elements, which may exist in the InternalElement and can't exist in a SystemUnitClass will not be imported to the new SystemUnitClass, these are the RoleRequirements, a RefBaseSystemUnitPath Attribute and all Mapping Objects.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public SystemUnitFamilyType CreateSystemUnitClass()
```

**VB**<br />
``` VB
Public Function CreateSystemUnitClass As SystemUnitFamilyType
```

**C++**<br />
``` C++
public:
SystemUnitFamilyType^ CreateSystemUnitClass()
```

**J#**<br />
``` J#
public SystemUnitFamilyType CreateSystemUnitClass()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_SystemUnitFamilyType">SystemUnitFamilyType</a><br />SystemUnitFamilyType.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />