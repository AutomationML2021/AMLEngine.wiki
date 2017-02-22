# ReferenceElement Class
 

ReferenceElement is a Tuple of an XmlElement and the Name of an Attributes, which is used to reference another Element. The reference may be used as a key to find the referenced Element.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Tuple(XmlElement, String)<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.Validation.ReferenceElement<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class ReferenceElement : Tuple<XmlElement, string>
```

**VB**<br />
``` VB
Public Class ReferenceElement
	Inherits Tuple(Of XmlElement, String)
```

**C++**<br />
``` C++
public ref class ReferenceElement : public Tuple<XmlElement^, String^>
```

**J#**<br />
``` J#
public class ReferenceElement extends Tuple<XmlElement, String>
```

The ReferenceElement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ReferenceElement__ctor">ReferenceElement</a></td><td>
Initializes a new instance of the ReferenceElement class.</td></tr></table>&nbsp;
<a href="#referenceelement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ReferenceElement_Element">Element</a></td><td>
Gets the element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ReferenceElement_ReferenceAttributeName">ReferenceAttributeName</a></td><td>
Gets the name of the reference attribute of the <a href="P_CAEX_ClassModel_Validation_ReferenceElement_Element">Element</a></td></tr></table>&nbsp;
<a href="#referenceelement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ReferenceElement_Equals">Equals</a></td><td>
Determines whether the specified Object is equal to this instance.
 (Overrides Tuple(T1, T2).Equals(Object).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ReferenceElement_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for this instance.
 (Overrides Tuple(T1, T2).GetHashCode().)</td></tr></table>&nbsp;
<a href="#referenceelement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />