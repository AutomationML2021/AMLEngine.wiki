# InternalElementType.ResolveInternalElementReferences Method 
 

Resolving all class references of sub-InternalElements of a this InternalElement and replacing them with instances of referenced classes.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void ResolveInternalElementReferences(
	List<string> referencedClassesList
)
```

**VB**<br />
``` VB
Public Sub ResolveInternalElementReferences ( 
	referencedClassesList As List(Of String)
)
```

**C++**<br />
``` C++
public:
void ResolveInternalElementReferences(
	List<String^>^ referencedClassesList
)
```

**J#**<br />
``` J#
public void ResolveInternalElementReferences(
	List<String> referencedClassesList
)
```


#### Parameters
&nbsp;<dl><dt>referencedClassesList</dt><dd>Type: System.Collections.Generic.List(String)<br />A list with already referenced classes. This list is used to avoid cyclic class referencing</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />