# ExternalizationExtensions.GetAllInternalElements Method (InstanceHierarchyType)
 

Returns an Enumerable of all internal elements in an Instance Hierarchy

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<InternalElementType> GetAllInternalElements(
	this InstanceHierarchyType instanceHierarchy
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetAllInternalElements ( 
	instanceHierarchy As InstanceHierarchyType
) As IEnumerable(Of InternalElementType)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<InternalElementType^>^ GetAllInternalElements(
	InstanceHierarchyType^ instanceHierarchy
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static IEnumerable<InternalElementType> GetAllInternalElements(
	InstanceHierarchyType instanceHierarchy
)
```


#### Parameters
&nbsp;<dl><dt>instanceHierarchy</dt><dd>Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">CAEX_ClassModel.InstanceHierarchyType</a><br />The instance hierarchy.</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>)<br />IEnumerable<InternalElementType>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InstanceHierarchyType">InstanceHierarchyType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_GetAllInternalElements">GetAllInternalElements Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />