# ActionExtensions.ForEachCAEXBasicObject(*T*) Method (IEnumerable(*T*), Action(*T*), Predicate(*T*))
 

Enumerate and call action on each CAEXBasicObject in the source collection for which a given predicate is true

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static void ForEachCAEXBasicObject<T>(
	this IEnumerable<T> source,
	Action<T> action,
	Predicate<T> condition
)
where T : CAEXBasicObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ForEachCAEXBasicObject(Of T As CAEXBasicObject) ( 
	source As IEnumerable(Of T),
	action As Action(Of T),
	condition As Predicate(Of T)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : CAEXBasicObject
static void ForEachCAEXBasicObject(
	IEnumerable<T>^ source, 
	Action<T>^ action, 
	Predicate<T>^ condition
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: System.Collections.Generic.IEnumerable(*T*)<br />Enumerable source collection</dd><dt>action</dt><dd>Type: System.Action(*T*)<br />Action Delegate</dd><dt>condition</dt><dd>Type: System.Predicate(*T*)<br />The condition.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:AMLEngineExtensions.ActionExtensions.ForEachCAEXBasicObject``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0},System.Predicate{``0})"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ActionExtensions">ActionExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ActionExtensions_ForEachCAEXBasicObject">ForEachCAEXBasicObject Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />