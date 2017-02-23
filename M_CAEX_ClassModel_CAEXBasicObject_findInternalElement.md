# CAEXBasicObject.findInternalElement Method 
 

Resolve a reference to an InternalElement and return the referenced element if found. Use FindFastByID for speed optimizations.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5

## Syntax

**C#**<br />
``` C#
public virtual InternalElementType findInternalElement(
	string referenceGUID
)
```

**C++**<br />
``` C++
public:
virtual InternalElementType^ findInternalElement(
	String^ referenceGUID
)
```


#### Parameters
&nbsp;<dl><dt>referenceGUID</dt><dd>Type: System.String<br />The GUID of the InternalElement</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InternalElementType">InternalElementType</a><br />The InternalElement with the specified GUID

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />