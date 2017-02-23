# CAEXBasicObject.CreateUniqueName(*T*) Method 
 

create a unique name for a new element in a collection

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public static string CreateUniqueName<T>(
	IEnumerable<T> elements,
	string name
)
where T : CAEXObject

```

**C++**<br />
``` C++
public:
generic<typename T>
where T : CAEXObject
static String^ CreateUniqueName(
	IEnumerable<T>^ elements, 
	String^ name
)
```


#### Parameters
&nbsp;<dl><dt>elements</dt><dd>Type: System.Collections.Generic.IEnumerable(*T*)<br />The elements.</dd><dt>name</dt><dd>Type: System.String<br />The name.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: String<br />System.String.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />