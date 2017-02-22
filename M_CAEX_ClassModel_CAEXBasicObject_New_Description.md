# CAEXBasicObject.New_Description Method 
 

Creating a new description element. An exception is thrown when a description element is already present.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public DescriptionType New_Description()
```

**VB**<br />
``` VB
Public Function New_Description As DescriptionType
```

**C++**<br />
``` C++
public:
virtual DescriptionType^ New_Description() sealed
```

**J#**<br />
``` J#
public final DescriptionType New_Description()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_DescriptionType">DescriptionType</a><br />A newly created DescriptionType element. An exception of type SchemaConformanceException is thrown when a description element is already present

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A description node is already existent. It is not allowed to add more than one description node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />