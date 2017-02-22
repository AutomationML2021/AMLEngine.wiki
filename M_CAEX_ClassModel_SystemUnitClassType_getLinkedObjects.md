# SystemUnitClassType.getLinkedObjects Method 
 

Getting a List of LinkedObjects object of this SystemUnitClass containing references to the concrete referenced InternalElements via an InternalLink.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public List<LinkedObjects> getLinkedObjects()
```

**VB**<br />
``` VB
Public Function getLinkedObjects As List(Of LinkedObjects)
```

**C++**<br />
``` C++
public:
List<LinkedObjects^>^ getLinkedObjects()
```

**J#**<br />
``` J#
public List<LinkedObjects> getLinkedObjects()
```


#### Return Value
Type: List(<a href="T_CAEX_ClassModel_LinkedObjects">LinkedObjects</a>)<br />A list of linkedObjects for this SystemUnitClass. This list is empty if no InternalLink exists

## See Also


#### Reference
<a href="T_CAEX_ClassModel_SystemUnitClassType">SystemUnitClassType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />