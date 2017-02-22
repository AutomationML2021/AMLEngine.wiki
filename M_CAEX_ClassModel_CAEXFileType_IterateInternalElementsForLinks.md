# CAEXFileType.IterateInternalElementsForLinks Method 
 

Iterating through all InternalElements starting with the given InternalElement and collecting all InternalLinks

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void IterateInternalElementsForLinks(
	InternalElementType internalElement,
	List<InternalElementType> internalElementsList
)
```

**VB**<br />
``` VB
Public Shared Sub IterateInternalElementsForLinks ( 
	internalElement As InternalElementType,
	internalElementsList As List(Of InternalElementType)
)
```

**C++**<br />
``` C++
public:
static void IterateInternalElementsForLinks(
	InternalElementType^ internalElement, 
	List<InternalElementType^>^ internalElementsList
)
```

**J#**<br />
``` J#
public static void IterateInternalElementsForLinks(
	InternalElementType internalElement,
	List<InternalElementType> internalElementsList
)
```


#### Parameters
&nbsp;<dl><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElement to check for InternalLinks</dd><dt>internalElementsList</dt><dd>Type: System.Collections.Generic.List(<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>)<br />The list that contains a list of InternalLinks for each InternalElement</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />