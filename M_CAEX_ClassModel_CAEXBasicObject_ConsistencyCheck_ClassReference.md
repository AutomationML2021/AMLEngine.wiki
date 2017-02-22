# CAEXBasicObject.ConsistencyCheck_ClassReference Method 
 

Check if the given classPath is a valid path to an existent class in the AML file.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public bool ConsistencyCheck_ClassReference(
	string classPath
)
```

**VB**<br />
``` VB
Public Function ConsistencyCheck_ClassReference ( 
	classPath As String
) As Boolean
```

**C++**<br />
``` C++
public:
bool ConsistencyCheck_ClassReference(
	String^ classPath
)
```

**J#**<br />
``` J#
public boolean ConsistencyCheck_ClassReference(
	String classPath
)
```


#### Parameters
&nbsp;<dl><dt>classPath</dt><dd>Type: System.String<br />The class path to check for validity.</dd></dl>

#### Return Value
Type: Boolean<br />True if a class at the given path exists, else false.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />