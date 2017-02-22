# CAEXFileType.RegisterCaexObjectsForNodeInsertedEvent Method 
 

Register an XMLNode Object for a NodeInserted Event in the CAEXFileTypes XMLDocument

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public void RegisterCaexObjectsForNodeInsertedEvent(
	XmlNode node,
	bool add,
	XmlNodeChangedEventHandler handler
)
```

**VB**<br />
``` VB
Public Sub RegisterCaexObjectsForNodeInsertedEvent ( 
	node As XmlNode,
	add As Boolean,
	handler As XmlNodeChangedEventHandler
)
```

**C++**<br />
``` C++
public:
void RegisterCaexObjectsForNodeInsertedEvent(
	XmlNode^ node, 
	bool add, 
	XmlNodeChangedEventHandler^ handler
)
```

**J#**<br />
``` J#
public void RegisterCaexObjectsForNodeInsertedEvent(
	XmlNode node,
	boolean add,
	XmlNodeChangedEventHandler handler
)
```


#### Parameters
&nbsp;<dl><dt>node</dt><dd>Type: System.Xml.XmlNode<br />the xmlNode of any CAEX-Object</dd><dt>add</dt><dd>Type: System.Boolean<br />true: add the handler; false: remove the handler</dd><dt>handler</dt><dd>Type: System.Xml.XmlNodeChangedEventHandler<br />the Handler</dd></dl>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />