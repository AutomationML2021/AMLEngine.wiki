# ExternalReferenceType.LoadToDocument Method 
 

Loads the external reference to the current CAEXDocument. Only those Libraries from the external reference file are loaded, which do not already exist in the current document. This Method doesn't change any references, which use the alias of this external reference. Use the Merge Reference Method <a href="M_CAEX_ClassModel_ExternalReferenceType_ResolveReference">ResolveReference()</a> to achieve this.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public IEnumerable<XmlNode> LoadToDocument(
	bool keepReference = true
)
```

**C++**<br />
``` C++
public:
IEnumerable<XmlNode^>^ LoadToDocument(
	bool keepReference = true
)
```


#### Parameters
&nbsp;<dl><dt>keepReference (Optional)</dt><dd>Type: System.Boolean<br />if set to `false`, the reference is removed from the current document.</dd></dl>

#### Return Value
Type: IEnumerable(XmlNode)

## See Also


#### Reference
<a href="T_CAEX_ClassModel_ExternalReferenceType">ExternalReferenceType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />