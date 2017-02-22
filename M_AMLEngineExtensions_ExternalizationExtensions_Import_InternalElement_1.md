# ExternalizationExtensions.Import_InternalElement Method (InternalElementType, InternalElementType, Boolean)
 

Importing an InternalElement from another document context. Unlike method Insert_InternalElement(..) InternalElements that are coming from other files can be inserted.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InternalElementType Import_InternalElement(
	this InternalElementType ie,
	InternalElementType intElem,
	bool asFirst = true
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Import_InternalElement ( 
	ie As InternalElementType,
	intElem As InternalElementType,
	Optional asFirst As Boolean = true
) As InternalElementType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InternalElementType^ Import_InternalElement(
	InternalElementType^ ie, 
	InternalElementType^ intElem, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InternalElementType Import_InternalElement(
	InternalElementType ie,
	InternalElementType intElem,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>ie</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElementeType (this) to import to.</dd><dt>intElem</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElement to import.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if set to `true` [as first].</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />InternalElementType.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ExternalizationExtensions">ExternalizationExtensions Class</a><br /><a href="Overload_AMLEngineExtensions_ExternalizationExtensions_Import_InternalElement">Import_InternalElement Overload</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />