# CAEXBasicObject.GetParent Method 
 

This method returns the parent CAEXBasicObject of the current CAEXBasicObject.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public CAEXBasicObject GetParent()
```

**VB**<br />
``` VB
Public Function GetParent As CAEXBasicObject
```

**C++**<br />
``` C++
public:
CAEXBasicObject^ GetParent()
```

**J#**<br />
``` J#
public CAEXBasicObject GetParent()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />the parent CAEXBasicObject

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>The object is not attached to an XmlNode</td></tr><tr><td>XmlException</td><td>The object has no parent</td></tr></table>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />