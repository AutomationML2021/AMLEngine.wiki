# CAEXFileType.UpdateCAEXObjectHashListsWithValidation Method 
 

**Note: This API is now obsolete.**

Updates the Hash Lists of all CAEXObjects and checks the consistency of the CAEXObjects. This Methods has a new Implementation in Version 3.0 and calls the <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a> Method, which uses additional Tables. The <a href="P_CAEX_ClassModel_CAEXFileType_IDHashList">IDHashList</a> and <a href="P_CAEX_ClassModel_CAEXFileType_PathHashList">PathHashList</a> are not used any more, but are still provided for downward compatibility.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute]
public int UpdateCAEXObjectHashListsWithValidation(
	ref Dictionary<string, CAEXBasicObject> iDAndNameErrorList,
	bool autoRepair
)
```

**VB**<br />
``` VB
<ObsoleteAttribute>
Public Function UpdateCAEXObjectHashListsWithValidation ( 
	ByRef iDAndNameErrorList As Dictionary(Of String, CAEXBasicObject),
	autoRepair As Boolean
) As Integer
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute]
int UpdateCAEXObjectHashListsWithValidation(
	Dictionary<String^, CAEXBasicObject^>^% iDAndNameErrorList, 
	bool autoRepair
)
```

**J#**<br />
``` J#
/** @attribute ObsoleteAttribute */
public int UpdateCAEXObjectHashListsWithValidation(
	/** @ref */Dictionary<String, CAEXBasicObject> iDAndNameErrorList,
	boolean autoRepair
)
```


#### Parameters
&nbsp;<dl><dt>iDAndNameErrorList</dt><dd>Type: System.Collections.Generic.Dictionary(String, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />string list with error comments</dd><dt>autoRepair</dt><dd>Type: System.Boolean<br />true if this method shall automatically repair ID and name related issues wherever possible.</dd></dl>

#### Return Value
Type: Int32<br />number of errors

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />