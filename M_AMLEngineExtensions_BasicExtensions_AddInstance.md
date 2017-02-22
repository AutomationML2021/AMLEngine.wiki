# BasicExtensions.AddInstance Method 
 

Inserts a new class instance to the parentInternalElement. If there are existing instances of the same Type, the Element is inserted after the last Element of that Type. Before Insertion, the Uniqueness of the Name among the siblings of that Type is checked.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool AddInstance(
	this InternalElementType parentInternalElement,
	CAEXObject newInstanceObject
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddInstance ( 
	parentInternalElement As InternalElementType,
	newInstanceObject As CAEXObject
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool AddInstance(
	InternalElementType^ parentInternalElement, 
	CAEXObject^ newInstanceObject
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean AddInstance(
	InternalElementType parentInternalElement,
	CAEXObject newInstanceObject
)
```


#### Parameters
&nbsp;<dl><dt>parentInternalElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The Parent-InternalElement</dd><dt>newInstanceObject</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXObject">CAEX_ClassModel.CAEXObject</a><br />The instance of a class to be inserted at the parentInternalElement. The instance can be of type InternalElementType or InterfaceClassType</dd></dl>

#### Return Value
Type: Boolean<br />True if insertion was successful, else false (name is not unique or wrong type of newInstanceObject)

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />