# ValidationElement Class
 

Class ValidationElement is a Tuple of an XmlElement and associated detailed Information about any inconsistencies, assigned with that Element.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Tuple(XmlElement, <a href="T_CAEX_ClassModel_Validation_ValidationKey">ValidationKey</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.Validation.ValidationElement<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public class ValidationElement : Tuple<XmlElement, ValidationKey>
```

**VB**<br />
``` VB
Public Class ValidationElement
	Inherits Tuple(Of XmlElement, ValidationKey)
```

**C++**<br />
``` C++
public ref class ValidationElement : public Tuple<XmlElement^, ValidationKey^>
```

**J#**<br />
``` J#
public class ValidationElement extends Tuple<XmlElement, ValidationKey>
```

The ValidationElement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_Validation_ValidationElement__ctor">ValidationElement</a></td><td>
Initializes a new instance of the ValidationElement class.</td></tr></table>&nbsp;
<a href="#validationelement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_AvailableRepairOptions">AvailableRepairOptions</a></td><td>
Gets the available repair options for this Validation Element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_CAEXElement">CAEXElement</a></td><td>
Gets the CAEX wrapped Xml-Element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_Element">Element</a></td><td>
Gets the Xml-Element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_OldGeneratedValidationText">OldGeneratedValidationText</a></td><td>
Gets the generated validation text, assigned to the <a href="P_CAEX_ClassModel_Validation_ValidationElement_Element">Element</a></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_RepairResult">RepairResult</a></td><td>
Gets informative text to the repair result</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_ValidatedAttribute">ValidatedAttribute</a></td><td>
Gets or sets the validated attribute.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CAEX_ClassModel_Validation_ValidationElement_ValidationDetail">ValidationDetail</a></td><td>
Gets the validation detail.</td></tr></table>&nbsp;
<a href="#validationelement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_Validation_ValidationElement_ValidateClassInstanceReference">ValidateClassInstanceReference</a></td><td>
Validates the class instance reference.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_Validation_ValidationElement_ValidateClassReference">ValidateClassReference</a></td><td>
Validates a class reference. It is checked, if the referenced class exists and if the new reference is without cycles</td></tr></table>&nbsp;
<a href="#validationelement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />