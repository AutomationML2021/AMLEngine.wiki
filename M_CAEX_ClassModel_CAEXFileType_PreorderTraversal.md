# CAEXFileType.PreorderTraversal Method 
 

Traversal method for a hierarchical tree, with identical childSelector for all tree nodes. The method uses a preorder algorithm without recursion for the deep traversal of the complete tree.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable PreorderTraversal(
	IEnumerator source,
	Func<Object, IEnumerator> childSelector
)
```

**VB**<br />
``` VB
Public Function PreorderTraversal ( 
	source As IEnumerator,
	childSelector As Func(Of Object, IEnumerator)
) As IEnumerable
```

**C++**<br />
``` C++
public:
IEnumerable^ PreorderTraversal(
	IEnumerator^ source, 
	Func<Object^, IEnumerator^>^ childSelector
)
```

**J#**<br />
``` J#
public IEnumerable PreorderTraversal(
	IEnumerator source,
	Func<Object, IEnumerator> childSelector
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: System.Collections.IEnumerator<br />The source.</dd><dt>childSelector</dt><dd>Type: System.Func(Object, IEnumerator)<br />The child selector.</dd></dl>

#### Return Value
Type: IEnumerable<br />IEnumerable.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />