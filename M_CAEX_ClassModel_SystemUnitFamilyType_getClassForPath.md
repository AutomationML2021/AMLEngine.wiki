# SystemUnitFamilyType.getClassForPath Method 
 

**Note: This API is now obsolete.**

Getting the class for a given path. The path value is evaluated via an XPath search through the document.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use getReferencedSystemUnitClass of base class CAEXBasicObject instead")]
public SystemUnitFamilyType getClassForPath(
	string referencedClassPath
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use getReferencedSystemUnitClass of base class CAEXBasicObject instead")>
Public Function getClassForPath ( 
	referencedClassPath As String
) As SystemUnitFamilyType
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use getReferencedSystemUnitClass of base class CAEXBasicObject instead")]
SystemUnitFamilyType^ getClassForPath(
	String^ referencedClassPath
)
```

**J#**<br />
``` J#
/** @attribute ObsoleteAttribute("Use getReferencedSystemUnitClass of base class CAEXBasicObject instead") */
public SystemUnitFamilyType getClassForPath(
	String referencedClassPath
)
```


#### Parameters
&nbsp;<dl><dt>referencedClassPath</dt><dd>Type: System.String<br />Full path to the desired class. Hierarchies are separated via slash "/"</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_SystemUnitFamilyType">SystemUnitFamilyType</a><br />The SystemUnitFamilyType class which is denoted by the given path, or null if no class is found at the given path

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitFamilyType">SystemUnitFamilyType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />