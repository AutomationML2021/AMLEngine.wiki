# SchemaConformanceException Class
 

Exception for violations of the CAEX Schema. An example for a violation is the insertion of more than one RoleRequirement object into an InternalElement.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;System.Exception<br />&nbsp;&nbsp;&nbsp;&nbsp;System.ApplicationException<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CAEX_ClassModel.SchemaConformanceException<br />
**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class SchemaConformanceException : ApplicationException
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class SchemaConformanceException
	Inherits ApplicationException
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class SchemaConformanceException : public ApplicationException
```

**J#**<br />
``` J#
/** @attribute SerializableAttribute */ 
public class SchemaConformanceException extends ApplicationException
```


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SchemaConformanceException__ctor">SchemaConformanceException()</a></td><td>
Initializes a new instance of the SchemaConformanceException class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SchemaConformanceException__ctor_1">SchemaConformanceException(String)</a></td><td>
Initializes a new instance of the SchemaConformanceException-class with the defined error message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CAEX_ClassModel_SchemaConformanceException__ctor_2">SchemaConformanceException(String, Exception)</a></td><td>
Initializes a new instance of the SchemaConformanceException class.</td></tr></table>&nbsp;
<a href="#schemaconformanceexception-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />