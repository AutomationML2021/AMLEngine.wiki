# ActionExtensions.FirstOrDefaultFromMany(*T*) Method 
 

Enumerate and call predicate on each Object in the Tree (this method performs a recursive descent ) until the predicate is true, then it returns with the found element .

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static T FirstOrDefaultFromMany<T>(
	this IEnumerable<T> source,
	Func<T, IEnumerable<T>> childrenSelector,
	Predicate<T> condition
)
where T : CAEXBasicObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FirstOrDefaultFromMany(Of T As CAEXBasicObject) ( 
	source As IEnumerable(Of T),
	childrenSelector As Func(Of T, IEnumerable(Of T)),
	condition As Predicate(Of T)
) As T
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : CAEXBasicObject
static T FirstOrDefaultFromMany(
	IEnumerable<T>^ source, 
	Func<T, IEnumerable<T>^>^ childrenSelector, 
	Predicate<T>^ condition
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: System.Collections.Generic.IEnumerable(*T*)<br />The source.</dd><dt>childrenSelector</dt><dd>Type: System.Func(*T*, IEnumerable(*T*))<br />The children selector.</dd><dt>condition</dt><dd>Type: System.Predicate(*T*)<br />The condition.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>CAEX-Object-Type</dd></dl>

#### Return Value
Type: *T*<br />The first CAEX-Object found, for which the test predicate gives true.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />