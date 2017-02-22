# CAEXBasicObject.New_Revision Method 
 

Creating a new revision element. According to CAEX schema each revision element must contain at least the two sub elements "RevisionDate" and "AuthorName". They are created with this revision object. The sibling order according to the CAEX Schema is preserved in that way, that revision nodes are always inserted nodes of type VersionType

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public RevisionType New_Revision(
	DateTime date,
	string author,
	bool asFirst = true
)
```

**VB**<br />
``` VB
Public Function New_Revision ( 
	date As DateTime,
	author As String,
	Optional asFirst As Boolean = true
) As RevisionType
```

**C++**<br />
``` C++
public:
virtual RevisionType^ New_Revision(
	DateTime^ date, 
	String^ author, 
	bool asFirst = true
) sealed
```

**J#**<br />
``` J#
public final RevisionType New_Revision(
	DateTime date,
	String author,
	boolean asFirst = true
)
```


#### Parameters
&nbsp;<dl><dt>date</dt><dd>Type: DateTime<br />The date.</dd><dt>author</dt><dd>Type: System.String<br />The author.</dd><dt>asFirst (Optional)</dt><dd>Type: System.Boolean<br />if `true`, the revision is prepended to any existing revisions, otherwise it's appended</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_RevisionType">RevisionType</a><br />A newly created RevisionType element.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />