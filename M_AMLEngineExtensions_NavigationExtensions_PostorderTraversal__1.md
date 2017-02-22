# NavigationExtensions.PostorderTraversal(*TSource*) Method 
 

Non Recursive Function for Postorder Traversal of an Element Tree

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TSource> PostorderTraversal<TSource>(
	this IEnumerable<TSource> source,
	Func<TSource, IEnumerable<TSource>> childSelector
)
where TSource : CAEXObject

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PostorderTraversal(Of TSource As CAEXObject) ( 
	source As IEnumerable(Of TSource),
	childSelector As Func(Of TSource, IEnumerable(Of TSource))
) As IEnumerable(Of TSource)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename TSource>
where TSource : CAEXObject
static IEnumerable<TSource>^ PostorderTraversal(
	IEnumerable<TSource>^ source, 
	Func<TSource, IEnumerable<TSource>^>^ childSelector
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: System.Collections.Generic.IEnumerable(*TSource*)<br />The collection to Traverse</dd><dt>childSelector</dt><dd>Type: System.Func(*TSource*, IEnumerable(*TSource*))<br />Function to select children</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Type of the CAEXObject</dd></dl>

#### Return Value
Type: IEnumerable(*TSource*)<br />the nodes of the tree in postorder sequence

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples
This sample shows how to call the Method to parse an Instance Hierachy 
```
 foreach
(InternalElementType element in
InstanceHierchy.InternalElement.Cast<InternalElementType>().PostorderTraversal
(element => element.InternalElement.Cast<InternalElementType>())) { Do Something }
```


## See Also


#### Reference
<a href="T_AMLEngineExtensions_NavigationExtensions">NavigationExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />