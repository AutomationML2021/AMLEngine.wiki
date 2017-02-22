# ConsistencyCheckExtensions.NameIsUnique(*T*) Method 
 

Check if a CAEXObject has an assigned name which is not null or empty and if there is no other object in a list of CAEXObjects with an identical name.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool NameIsUnique<T>(
	this IEnumerable<T> caexObjects,
	CAEXObject caexObject
)
where T : CAEXObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function NameIsUnique(Of T As CAEXObject) ( 
	caexObjects As IEnumerable(Of T),
	caexObject As CAEXObject
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : CAEXObject
static bool NameIsUnique(
	IEnumerable<T>^ caexObjects, 
	CAEXObject^ caexObject
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>caexObjects</dt><dd>Type: System.Collections.Generic.IEnumerable(*T*)<br />The caex objects.</dd><dt>caexObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />The caex object.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:AMLEngineExtensions.ConsistencyCheckExtensions.NameIsUnique``1(System.Collections.Generic.IEnumerable{``0},CAEX_ClassModel.CAEXObject)"\]</dd></dl>

#### Return Value
Type: Boolean<br />`true` if name is unique, `false` otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />