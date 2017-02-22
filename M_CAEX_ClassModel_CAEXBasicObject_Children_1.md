# CAEXBasicObject.Children Method (Type, Func(XmlNode, CAEXBasicObject))
 

Gets all Children of this instance which are of the specified childrenType. This returns only the direct Children.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<CAEXBasicObject> Children(
	Type childrenType,
	Func<XmlNode, CAEXBasicObject> creator
)
```

**VB**<br />
``` VB
Public Function Children ( 
	childrenType As Type,
	creator As Func(Of XmlNode, CAEXBasicObject)
) As IEnumerable(Of CAEXBasicObject)
```

**C++**<br />
``` C++
public:
IEnumerable<CAEXBasicObject^>^ Children(
	Type^ childrenType, 
	Func<XmlNode^, CAEXBasicObject^>^ creator
)
```

**J#**<br />
``` J#
public IEnumerable<CAEXBasicObject> Children(
	Type childrenType,
	Func<XmlNode, CAEXBasicObject> creator
)
```


#### Parameters
&nbsp;<dl><dt>childrenType</dt><dd>Type: System.Type<br />The Type of the Children's</dd><dt>creator</dt><dd>Type: System.Func(XmlNode, <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />The Creator Method for the Wrapper</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>)<br />IEnumerable<CAEXBasicObject>.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXBasicObject_Children">Children Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br /><a href="M_CAEX_ClassModel_CAEXBasicObject_Children__1">CAEXBasicObject.Children(T)()</a><br />