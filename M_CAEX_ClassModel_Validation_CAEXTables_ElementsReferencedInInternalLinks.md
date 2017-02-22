# CAEXTables.ElementsReferencedInInternalLinks Method 
 

Gets all InternalElements and SystemUnitClasses that are referenced in all InternalLinks in the current Document. If an Element is referenced more than one time, it is returned only once. The Method will block, if any update tasks are pending.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXObject> ElementsReferencedInInternalLinks()
```

**VB**<br />
``` VB
Public Function ElementsReferencedInInternalLinks As IEnumerable(Of CAEXObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXObject^>^ ElementsReferencedInInternalLinks()
```

**J#**<br />
``` J#
public IEnumerable<CAEXObject> ElementsReferencedInInternalLinks()
```


#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>)<br />An IEnumerable<CAEXObject> of all referenced Elements

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />