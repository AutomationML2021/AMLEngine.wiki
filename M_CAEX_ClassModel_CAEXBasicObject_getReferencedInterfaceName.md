# CAEXBasicObject.getReferencedInterfaceName Method 
 

Getting the name of the referenced Interface. Use FindFastByPath for speed optimizations.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public string getReferencedInterfaceName(
	string reference
)
```

**C++**<br />
``` C++
public:
String^ getReferencedInterfaceName(
	String^ reference
)
```


#### Parameters
&nbsp;<dl><dt>reference</dt><dd>Type: System.String<br />A reference to a interface class in form GUID:InterfaceClass</dd></dl>

#### Return Value
Type: String<br />The name of the referenced interface class or string.empty if separator char not found in string

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />