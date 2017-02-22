# ConsistencyCheckExtensions.RepairCAEXDoc Method 
 

**Note: This API is now obsolete.**

Repairs this CAEX document against missing or double ID's, missing vendor specific meta information, wrong schema name, wrong schema location

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute]
public static int RepairCAEXDoc(
	this CAEXDocument myDoc,
	ref Dictionary<string, CAEXBasicObject> repairList
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<ObsoleteAttribute>
Public Shared Function RepairCAEXDoc ( 
	myDoc As CAEXDocument,
	ByRef repairList As Dictionary(Of String, CAEXBasicObject)
) As Integer
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
[ObsoleteAttribute]
static int RepairCAEXDoc(
	CAEXDocument^ myDoc, 
	Dictionary<String^, CAEXBasicObject^>^% repairList
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
/** @attribute ObsoleteAttribute */
public static int RepairCAEXDoc(
	CAEXDocument myDoc,
	/** @ref */Dictionary<String, CAEXBasicObject> repairList
)
```


#### Parameters
&nbsp;<dl><dt>myDoc</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXDocument">CAEX_ClassModel.CAEXDocument</a><br />the CAEXDocument</dd><dt>repairList</dt><dd>Type: System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />a list of repair comments</dd></dl>

#### Return Value
Type: Int32<br />number of ID related errors

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_ConsistencyCheckExtensions">ConsistencyCheckExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />