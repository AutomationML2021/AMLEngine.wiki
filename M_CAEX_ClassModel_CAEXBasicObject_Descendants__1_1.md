# CAEXBasicObject.Descendants(*T*) Method (Func(XmlNode, *T*))
 

Gets all Descendants of this instance which are of Type T. This returns all subordinate Children and their Descendants.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<T> Descendants<T>(
	Func<XmlNode, T> creator
)
where T : CAEXBasicObject

```

**VB**<br />
``` VB
Public Function Descendants(Of T As CAEXBasicObject) ( 
	creator As Func(Of XmlNode, T)
) As IEnumerable(Of T)
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : CAEXBasicObjectIEnumerable<T>^ Descendants(
	Func<XmlNode^, T>^ creator
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>creator</dt><dd>Type: System.Func(XmlNode, *T*)<br />The Creator Method for the CAEX-Wrapper</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The CAEX Wrapper Type of the selected Descendants</dd></dl>

#### Return Value
Type: IEnumerable(*T*)<br />IEnumerable<T>.

## Examples

```
 foreach (InstanceHierarchyType ih in MyDocument.CAEXFile.InstanceHierarchies())
 {
   foreach (InternalElementType ie in ih.Descendants <InternalElementType> ( n=>new InternalElementType(n))
   {
     // do something
   }
}
```


## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />