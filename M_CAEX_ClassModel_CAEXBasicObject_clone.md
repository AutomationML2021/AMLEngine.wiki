# CAEXBasicObject.clone Method 
 

Create a clone of this object via reflection. The underlying XMLNode is normally cloned and a new instance of this class is created via Activator.CreateInstance with the cloned xml node. If an object of type InternalElement should be cloned, the method create_unique copy is called instead of using reflection to automatically get new GUIDs assigned.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public TypeBase clone()
```

**VB**<br />
``` VB
Public Function clone As TypeBase
```

**C++**<br />
``` C++
public:
TypeBase^ clone()
```

**J#**<br />
``` J#
public TypeBase clone()
```


#### Return Value
Type: TypeBase<br />A clone copy of this object

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />