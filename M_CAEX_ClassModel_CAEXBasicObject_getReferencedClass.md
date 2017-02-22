# CAEXBasicObject.getReferencedClass Method 
 

Getting the XmlNode for a class path. Use FindFastByPath for speed optimizations.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public virtual XmlNode getReferencedClass(
	string referencedClassPath
)
```

**VB**<br />
``` VB
Public Overridable Function getReferencedClass ( 
	referencedClassPath As String
) As XmlNode
```

**C++**<br />
``` C++
public:
virtual XmlNode^ getReferencedClass(
	String^ referencedClassPath
)
```

**J#**<br />
``` J#
public XmlNode getReferencedClass(
	String referencedClassPath
)
```


#### Parameters
&nbsp;<dl><dt>referencedClassPath</dt><dd>Type: System.String<br />The full path to the referenced class. Hierarchies are separated via slash "/"</dd></dl>

#### Return Value
Type: XmlNode<br />The XmlNode of the desired class, or null if none found. Use FindFastByID for speed optimizations.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />