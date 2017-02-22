# RevisionType.New_OldVersion Method 
 

Adding a new OldVersion node to this revision. An SchemaConformanceException is thrown when an OldVersion node is already existent.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public stringType New_OldVersion()
```

**VB**<br />
``` VB
Public Function New_OldVersion As stringType
```

**C++**<br />
``` C++
public:
virtual stringType^ New_OldVersion() sealed
```

**J#**<br />
``` J#
public final stringType New_OldVersion()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_xs_stringType">stringType</a><br />A new OldVersion node

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A oldVersion node is already existent. It is not allowed to add more than one oldVersion nodes to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_RevisionType">RevisionType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />