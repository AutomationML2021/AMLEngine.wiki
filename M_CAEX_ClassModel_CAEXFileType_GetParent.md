# CAEXFileType.GetParent Method (CAEXBasicObject)
 

This method returns the parent CAEXBasicObject of the current CAEXBasicObject.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXBasicObject GetParent(
	CAEXBasicObject obj
)
```

**VB**<br />
``` VB
Public Function GetParent ( 
	obj As CAEXBasicObject
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
CAEXBasicObject^ GetParent(
	CAEXBasicObject^ obj
)
```

**J#**<br />
``` J#
public CAEXBasicObject GetParent(
	CAEXBasicObject obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />the CAEX Basic Object</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />the parent CAEXBasicObject

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>node</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXFileType_GetParent">GetParent Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />