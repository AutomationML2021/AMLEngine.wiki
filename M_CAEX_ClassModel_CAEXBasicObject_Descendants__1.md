# CAEXBasicObject.Descendants(*T*) Method 
 

Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<T> Descendants<T>()
where T : CAEXBasicObject

```

**VB**<br />
``` VB
Public Function Descendants(Of T As CAEXBasicObject) As IEnumerable(Of T)
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : CAEXBasicObjectIEnumerable<T>^ Descendants()
```

**J#**<br />
``` J#

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The CAEX Wrapper Type of the selected Descendants</dd></dl>

#### Return Value
Type: IEnumerable(*T*)<br />IEnumerable<T>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />