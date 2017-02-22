# ExternalDataReference.IsDocumentElement Method 
 

Determines whether the specified internal element is a document element.

**Namespace:**&nbsp;<a href="N_AML_ExternalDataReference">AML.ExternalDataReference</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsDocumentElement(
	this InternalElementType documentElement
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsDocumentElement ( 
	documentElement As InternalElementType
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool IsDocumentElement(
	InternalElementType^ documentElement
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static boolean IsDocumentElement(
	InternalElementType documentElement
)
```


#### Parameters
&nbsp;<dl><dt>documentElement</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The internal element.</dd></dl>

#### Return Value
Type: Boolean<br />`true` if [is document element] [the specified internal element]; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AML_ExternalDataReference_ExternalDataReference">ExternalDataReference Class</a><br /><a href="N_AML_ExternalDataReference">AML.ExternalDataReference Namespace</a><br />