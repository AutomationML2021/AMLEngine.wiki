# OrdinalScaledTypeType.New_RequiredValue Method 
 

Adding a new RequiredValue to this ordinal scaled constraint

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public anyType New_RequiredValue()
```

**C++**<br />
``` C++
public:
anyType^ New_RequiredValue()
```


#### Return Value
Type: anyType<br />The new RequiredValue element

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A RequiredValue node is already existent. It is not allowed to add more than one RequiredValue nodes to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_OrdinalScaledTypeType">OrdinalScaledTypeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />