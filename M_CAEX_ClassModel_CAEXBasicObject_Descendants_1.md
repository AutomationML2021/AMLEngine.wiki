# CAEXBasicObject.Descendants Method (Type, Func(XmlNode, CAEXBasicObject))
 

Gets all Descendants of this instance which are of the specified descendantType. This returns all subordinate Children and their Descendants.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXBasicObject> Descendants(
	Type descendantType,
	Func<XmlNode, CAEXBasicObject> creator
)
```

**VB**<br />
``` VB
Public Function Descendants ( 
	descendantType As Type,
	creator As Func(Of XmlNode, CAEXBasicObject)
) As IEnumerable(Of CAEXBasicObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXBasicObject^>^ Descendants(
	Type^ descendantType, 
	Func<XmlNode^, CAEXBasicObject^>^ creator
)
```

**J#**<br />
``` J#
public IEnumerable<CAEXBasicObject> Descendants(
	Type descendantType,
	Func<XmlNode, CAEXBasicObject> creator
)
```


#### Parameters
&nbsp;<dl><dt>descendantType</dt><dd>Type: System.Type<br />The Type of the Descendants</dd><dt>creator</dt><dd>Type: System.Func(XmlNode, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />The Creator Method for the Wrapper</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />IEnumerable<CAEXBasicObject>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br /><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants__1">CAEXBasicObject.Descendants(T)()</a><br />