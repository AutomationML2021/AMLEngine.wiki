# PathReferenceElement Class
 

Class PathReferenceElement is a Tuple of an XmlElement and the Name of an Attributes, which is a CAEXPath. The CAEXPath may be used as a key to the <a href="P_CAEX_ClassModel_Validation_CAEXTables_PathTable">PathTable</a> to find the referenced Element.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Tuple(XmlElement, String)<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.Validation.PathReferenceElement<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class PathReferenceElement : Tuple<XmlElement, string>
```

**VB**<br />
``` VB
Public Class PathReferenceElement
	Inherits Tuple(Of XmlElement, String)
```

**C++**<br />
``` C++
public ref class PathReferenceElement : public Tuple<XmlElement^, String^>
```

**J#**<br />
``` J#
public class PathReferenceElement extends Tuple<XmlElement, String>
```

The PathReferenceElement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_PathReferenceElement__ctor">PathReferenceElement</a></td><td>
Initializes a new instance of the PathReferenceElement class.</td></tr></table>&nbsp;
<a href="#pathreferenceelement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_PathReferenceElement_Element">Element</a></td><td>
Gets the element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_PathReferenceElement_ReferenceAttributeName">ReferenceAttributeName</a></td><td>
Gets the name of the reference attribute of the <a href="P_CAEX_ClassModel_Validation_PathReferenceElement_Element">Element</a></td></tr></table>&nbsp;
<a href="#pathreferenceelement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />