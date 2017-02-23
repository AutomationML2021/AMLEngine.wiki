# InternalLinkType.LowestCommonAncestor Method 
 

gets the Lowest common ancestor of the specified classes. This is a valid element to store an internal link. If no common ancestor is defined, the Class, which has the highest level in the Hierarchy is returned.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public static SystemUnitClassType LowestCommonAncestor(
	SystemUnitClassType AClass,
	SystemUnitClassType BClass
)
```

**C++**<br />
``` C++
public:
static SystemUnitClassType^ LowestCommonAncestor(
	SystemUnitClassType^ AClass, 
	SystemUnitClassType^ BClass
)
```


#### Parameters
&nbsp;<dl><dt>AClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />a class.</dd><dt>BClass</dt><dd>Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">CAEX_ClassModel.SystemUnitClassType</a><br />The b class.</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType</a><br />SystemUnitClassType.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalLinkType">InternalLinkType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />