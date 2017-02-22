# BasicExtensions.AddNewInternalElement Method (InstanceHierarchyType, String)
 

Creates a new InternalElement and inserts it after the last InternalElement of the parent InstanceHierarchy if the elementName is unique among the childs. The ChangeMode is set to the Value 'Create'

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InternalElementType AddNewInternalElement(
	this InstanceHierarchyType parentInstanceHierarchy,
	string elementName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddNewInternalElement ( 
	parentInstanceHierarchy As InstanceHierarchyType,
	elementName As String
) As InternalElementType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InternalElementType^ AddNewInternalElement(
	InstanceHierarchyType^ parentInstanceHierarchy, 
	String^ elementName
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InternalElementType AddNewInternalElement(
	InstanceHierarchyType parentInstanceHierarchy,
	String elementName
)
```


#### Parameters
&nbsp;<dl><dt>parentInstanceHierarchy</dt><dd>Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">CAEX_ClassModel.InstanceHierarchyType</a><br />Parent InstanceHierarchy of the new InternalElement</dd><dt>elementName</dt><dd>Type: System.String<br />Name of the new InternalElement</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />the new InternalElement or null, if the elementName is not unique

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InstanceHierarchyType">InstanceHierarchyType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_BasicExtensions_AddNewInternalElement">AddNewInternalElement Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />