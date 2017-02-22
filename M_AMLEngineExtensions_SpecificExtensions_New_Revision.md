# SpecificExtensions.New_Revision Method 
 

Creates a new Revision object including dataTime and AuthorName

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static RevisionType New_Revision(
	this CAEXBasicObject obj,
	DateTime dateTime,
	string authorName,
	bool asFirst = true
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function New_Revision ( 
	obj As CAEXBasicObject,
	dateTime As DateTime,
	authorName As String,
	Optional asFirst As Boolean = true
) As RevisionType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static RevisionType^ New_Revision(
	CAEXBasicObject^ obj, 
	DateTime dateTime, 
	String^ authorName, 
	bool asFirst = true
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static RevisionType New_Revision(
	CAEXBasicObject obj,
	DateTime dateTime,
	String authorName,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />a CAEXBasicObject</dd><dt>dateTime</dt><dd>Type: System.DateTime<br />the Revision date and time</dd><dt>authorName</dt><dd>Type: System.String<br />the authors name</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if `true`, the revision is prepended to any existing revisions, otherwise it's appended</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_RevisionType">RevisionType</a><br />nothing

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />