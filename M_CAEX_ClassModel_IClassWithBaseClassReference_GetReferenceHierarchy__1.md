# IClassWithBaseClassReference.GetReferenceHierarchy(*T*) Method 
 

Gets the reference (Inheritance) hierarchy including the actual class

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
Queue<IClassWithBaseClassReference> GetReferenceHierarchy<T>(
	T startElement
)
where T : class, IClassWithBaseClassReference

```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, IClassWithBaseClassReferenceQueue<IClassWithBaseClassReference^>^ GetReferenceHierarchy(
	T startElement
)
```


#### Parameters
&nbsp;<dl><dt>startElement</dt><dd>Type: *T*<br />The start element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: Queue(<a href="T_CAEX_ClassModel_IClassWithBaseClassReference">IClassWithBaseClassReference</a>)<br />Queue<IClassWithBaseClassReference>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_IClassWithBaseClassReference">IClassWithBaseClassReference Interface</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />