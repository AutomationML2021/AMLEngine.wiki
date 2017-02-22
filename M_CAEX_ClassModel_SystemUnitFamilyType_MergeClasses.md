# SystemUnitFamilyType.MergeClasses Method 
 

Merging a class with the elements of its referenced base class. Header elements are not merged!

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void MergeClasses(
	SystemUnitFamilyType clonedClass,
	SystemUnitFamilyType baseClass
)
```

**VB**<br />
``` VB
Public Shared Sub MergeClasses ( 
	clonedClass As SystemUnitFamilyType,
	baseClass As SystemUnitFamilyType
)
```

**C++**<br />
``` C++
public:
static void MergeClasses(
	SystemUnitFamilyType^ clonedClass, 
	SystemUnitFamilyType^ baseClass
)
```

**J#**<br />
``` J#
public static void MergeClasses(
	SystemUnitFamilyType clonedClass,
	SystemUnitFamilyType baseClass
)
```


#### Parameters
&nbsp;<dl><dt>clonedClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitFamilyType">CAEX_ClassModel.SystemUnitFamilyType</a><br />The class to insert the base class elements to</dd><dt>baseClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitFamilyType">CAEX_ClassModel.SystemUnitFamilyType</a><br />The base class to merge with</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitFamilyType">SystemUnitFamilyType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />