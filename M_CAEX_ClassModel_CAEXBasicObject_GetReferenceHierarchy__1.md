# CAEXBasicObject.GetReferenceHierarchy(*T*) Method 
 

Getting the reference hierarchy. hierarchy is build up as a queue. the most specialized class is first one in queue

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public Queue<IClassWithBaseClassReference> GetReferenceHierarchy<T>(
	T startElement
)
where T : class, IClassWithBaseClassReference

```

**VB**<br />
``` VB
Public Function GetReferenceHierarchy(Of T As {Class, IClassWithBaseClassReference}) ( 
	startElement As T
) As Queue(Of IClassWithBaseClassReference)
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : ref class, IClassWithBaseClassReference
virtual Queue<IClassWithBaseClassReference^>^ GetReferenceHierarchy(
	T startElement
) sealed
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>startElement</dt><dd>Type: *T*<br />the element to start with</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>te type of the start element</dd></dl>

#### Return Value
Type: Queue(<a href="T_CAEX_ClassModel_IClassWithBaseClassReference">IClassWithBaseClassReference</a>)<br />a queue

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />