# CAEXBasicObject.New_Copyright Method 
 

Adding an new Copyright node to this object. If a Copyright node is already existent when calling this method an exception is thrown.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CopyrightType New_Copyright()
```

**VB**<br />
``` VB
Public Function New_Copyright As CopyrightType
```

**C++**<br />
``` C++
public:
virtual CopyrightType^ New_Copyright() sealed
```

**J#**<br />
``` J#
public final CopyrightType New_Copyright()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_CopyrightType">CopyrightType</a><br />A new Copyright node

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_CAEX_ClassModel_SchemaConformanceException">SchemaConformanceException</a></td><td>A copyright node is already existent. It is not allowed to add more than one copyright node to current element according to CAEX Schema</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />