# InternalElementType.MergeContent Method 
 

Merging an InternalElement with the elements of another InternalElement. Header elements are not merged! As Attribute Names are unique, they are not duplicated but the according attribute from contentToMergeWith InternalElement is used to override this one.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public InternalElementType MergeContent(
	InternalElementType contentToMergeWith,
	bool mergeRole
)
```

**VB**<br />
``` VB
Public Function MergeContent ( 
	contentToMergeWith As InternalElementType,
	mergeRole As Boolean
) As InternalElementType
```

**C++**<br />
``` C++
public:
InternalElementType^ MergeContent(
	InternalElementType^ contentToMergeWith, 
	bool mergeRole
)
```

**J#**<br />
``` J#
public InternalElementType MergeContent(
	InternalElementType contentToMergeWith,
	boolean mergeRole
)
```


#### Parameters
&nbsp;<dl><dt>contentToMergeWith</dt><dd>Type: <a href="T_CAEX_ClassModel_InternalElementType">CAEX_ClassModel.InternalElementType</a><br />The InternalElement to merge content with</dd><dt>mergeRole</dt><dd>Type: System.Boolean<br />If true, RoleRequirements and MappingObject are copied from given InternalElement to this InternalElement</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />The object with merged content.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_InternalElementType">InternalElementType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />