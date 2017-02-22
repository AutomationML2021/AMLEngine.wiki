# BasicExtensions.AddInternalElement Method 
 

Add an internalElement to the parentInstanceHierarchy. If there are existing internalElements, the Element is inserted after the last Child. Before Insertion, the Uniqueness of the Name among the children is checked.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool AddInternalElement(
	this InstanceHierarchyType instanceHierarchy,
	CAEXObject internalElement
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddInternalElement ( 
	instanceHierarchy As InstanceHierarchyType,
	internalElement As CAEXObject
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool AddInternalElement(
	InstanceHierarchyType^ instanceHierarchy, 
	CAEXObject^ internalElement
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean AddInternalElement(
	InstanceHierarchyType instanceHierarchy,
	CAEXObject internalElement
)
```


#### Parameters
&nbsp;<dl><dt>instanceHierarchy</dt><dd>Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">CAEX_ClassModel.InstanceHierarchyType</a><br />the InstanceHierarchy</dd><dt>internalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />The internalElement to be inserted at the parentInternalElement.</dd></dl>

#### Return Value
Type: Boolean<br />True if insertion was successful, else false (name is not unique or wrong type of internalElement)

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InstanceHierarchyType">InstanceHierarchyType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />