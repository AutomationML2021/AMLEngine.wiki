# ConsistencyCheckExtensions.CheckFastMultipleIDs Method 
 

**Note: This API is now obsolete.**

Performs a document wide validation check across all object instances - missing vendor specific meta information - missing or wrong schema location - wrong schema name - double IDs - missing IDs - double names - warning if forbidden characters are used which are @ : and / - checks existence of all external files Validates this CAEX document against missing or double ID's, missing vendor specific meta information, wrong schema name, wrong schema location Works very fast based on Hash Tables instead of XPath.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute]
public static int CheckFastMultipleIDs(
	this CAEXDocument myDoc,
	ref Dictionary<string, CAEXBasicObject> IDAndNameErrorList,
	bool autoRepair = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<ObsoleteAttribute>
Public Shared Function CheckFastMultipleIDs ( 
	myDoc As CAEXDocument,
	ByRef IDAndNameErrorList As Dictionary(Of String, CAEXBasicObject),
	Optional autoRepair As Boolean = false
) As Integer
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
[ObsoleteAttribute]
static int CheckFastMultipleIDs(
	CAEXDocument^ myDoc, 
	Dictionary<String^, CAEXBasicObject^>^% IDAndNameErrorList, 
	bool autoRepair = false
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
/** @attribute ObsoleteAttribute */
public static int CheckFastMultipleIDs(
	CAEXDocument myDoc,
	/** @ref */Dictionary<String, CAEXBasicObject> IDAndNameErrorList,
	boolean autoRepair = false
)
```


#### Parameters
&nbsp;<dl><dt>myDoc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />CAEX document to be checked</dd><dt>IDAndNameErrorList</dt><dd>Type: System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />list of error information</dd><dt>autoRepair (Optional)</dt><dd>Type: System.Boolean<br />true if errors are automatically fixed if possible</dd></dl>

#### Return Value
Type: Int32<br />number of ID related errors

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
The Validation of Version, Schema and Writer Header is now done in the Validation Method itself. The Implementation has been moved to the Validation Namespace <a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />