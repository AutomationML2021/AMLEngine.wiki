# IClassWithBaseClassReference.GetReferenceHierarchy(*T*) Method 
 

Gets the reference (Inheritance) hierarchy including the actual class

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
Queue<IClassWithBaseClassReference> GetReferenceHierarchy<T>(
	T startElement
)
where T : class, IClassWithBaseClassReference

```

**VB**<br />
``` VB
Function GetReferenceHierarchy(Of T As {Class, IClassWithBaseClassReference}) ( 
	startElement As T
) As Queue(Of IClassWithBaseClassReference)
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, IClassWithBaseClassReferenceQueue<IClassWithBaseClassReference^>^ GetReferenceHierarchy(
	T startElement
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>startElement</dt><dd>Type: *T*<br />The start element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CAEX_ClassModel.IClassWithBaseClassReference.GetReferenceHierarchy``1(``0)"\]</dd></dl>

#### Return Value
Type: Queue(<a href="T_CAEX_ClassModel_IClassWithBaseClassReference">IClassWithBaseClassReference</a>)<br />Queue<IClassWithBaseClassReference>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_IClassWithBaseClassReference">IClassWithBaseClassReference Interface</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />