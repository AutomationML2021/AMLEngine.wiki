# ConsistencyCheckExtensions.CheckFastReferenceConsistency Method 
 

**Note: This API is now obsolete.**

Performs a document wide reference related consistency check across all Hierarchies and Libraries - checks existence of all references - checks existence of all external files - checks validity of all internal links - only works within the current CAEX document, does not perform a merge - works very fast based on Hash Tables instead of XPath

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute]
public static int CheckFastReferenceConsistency(
	this CAEXDocument myDoc,
	ref Dictionary<string, CAEXBasicObject> referenceErrorList
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<ObsoleteAttribute>
Public Shared Function CheckFastReferenceConsistency ( 
	myDoc As CAEXDocument,
	ByRef referenceErrorList As Dictionary(Of String, CAEXBasicObject)
) As Integer
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
[ObsoleteAttribute]
static int CheckFastReferenceConsistency(
	CAEXDocument^ myDoc, 
	Dictionary<String^, CAEXBasicObject^>^% referenceErrorList
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
/** @attribute ObsoleteAttribute */
public static int CheckFastReferenceConsistency(
	CAEXDocument myDoc,
	/** @ref */Dictionary<String, CAEXBasicObject> referenceErrorList
)
```


#### Parameters
&nbsp;<dl><dt>myDoc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />the CAEX document</dd><dt>referenceErrorList</dt><dd>Type: System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />a list of objects which caused errors while validation</dd></dl>

#### Return Value
Type: Int32<br />the number of errors found during validation

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />