# CAEXBasicObject.FirstAncestor(*T*) Method 
 

Gets the first ancestor of the specified type for this CaexObject

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public T FirstAncestor<T>()
where T : CAEXBasicObject

```

**VB**<br />
``` VB
Public Function FirstAncestor(Of T As CAEXBasicObject) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : CAEXBasicObject
T FirstAncestor()
```

**J#**<br />
``` J#

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the Ancestor</dd></dl>

#### Return Value
Type: *T*<br />The first ancestor of type T.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />