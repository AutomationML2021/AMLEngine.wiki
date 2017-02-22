# OrdinalScaledTypeType.New_RequiredMaxValue Method 
 

Adding a new RequiredMaxValue to this ordinal scaled constraint

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public anyType New_RequiredMaxValue()
```

**VB**<br />
``` VB
Public Function New_RequiredMaxValue As anyType
```

**C++**<br />
``` C++
public:
anyType^ New_RequiredMaxValue()
```

**J#**<br />
``` J#
public anyType New_RequiredMaxValue()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_xs_anyType">anyType</a><br />The new RequiredMaxValue element

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A RequiredMaxValue node is already existent. It is not allowed to add more than one RequiredMaxValue nodes to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_OrdinalScaledTypeType">OrdinalScaledTypeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />