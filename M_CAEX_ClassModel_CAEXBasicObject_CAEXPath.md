# CAEXBasicObject.CAEXPath Method 
 

Get the path to this in the object tree. For all objects, it returns the XML full Node Path except for Interface instances, then it returns GUID:InterfaceName.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public string CAEXPath()
```

**C++**<br />
``` C++
public:
String^ CAEXPath()
```


#### Return Value
Type: String<br />For classes, it returns the XML full Node Path. For Interface instances, it returns GUID:InterfaceName.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />