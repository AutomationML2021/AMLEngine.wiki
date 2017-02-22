# OrdinalScaledTypeType.New_RequiredMinValue Method 
 

Adding a new requiredMinValue to this ordinal scaled constraint

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public anyType New_RequiredMinValue()
```

**VB**<br />
``` VB
Public Function New_RequiredMinValue As anyType
```

**C++**<br />
``` C++
public:
anyType^ New_RequiredMinValue()
```

**J#**<br />
``` J#
public anyType New_RequiredMinValue()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_xs_anyType">anyType</a><br />The new RequiredMinValue element

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A RequiredMinValue node is already existent. It is not allowed to add more than one RequiredMinValue nodes to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_OrdinalScaledTypeType">OrdinalScaledTypeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />