# CAEXFileType.AllElementsWithInternalLinks Method 
 

Getting an enumerable of all Elements with InternalLinks of all InstanceHierarchies and SystemUnitClassLibraries in the CAEXFile. The enumeration may return InternalElements or SystemUnitClass elements.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXBasicObject> AllElementsWithInternalLinks()
```

**VB**<br />
``` VB
Public Function AllElementsWithInternalLinks As IEnumerable(Of CAEXBasicObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXBasicObject^>^ AllElementsWithInternalLinks()
```

**J#**<br />
``` J#
public IEnumerable<CAEXBasicObject> AllElementsWithInternalLinks()
```


#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />An IEnumerable with SystemUnitClasses is returned.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />