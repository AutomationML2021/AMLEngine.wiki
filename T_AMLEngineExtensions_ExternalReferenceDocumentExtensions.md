# ExternalReferenceDocumentExtensions Class
 

Class ExternalReferenceDocumentExtensions contains specific extensions to determine inheritance relations where the inheritance tree contains references which are not resolvable in the document but via an alias reference resolved in external referenced documents.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.ExternalReferenceDocumentExtensions<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class ExternalReferenceDocumentExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ExternalReferenceDocumentExtensions
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class ExternalReferenceDocumentExtensions abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class ExternalReferenceDocumentExtensions
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom_1">ClassIsDerivedFrom(IClassWithBaseClassReference, CAEXObject)</a></td><td>
Determines, if the specified class is directly or indirectly (across multiple generations) a descendant of the specified base class. This method can be used, if the classes are distributed over different caex documents, the documents should be referenced by external references and alias references. If a referenced document needs to be loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom_2">ClassIsDerivedFrom(IClassWithBaseClassReference, String)</a></td><td>
Determines, if the specified class is directly or indirectly (across multiple generations) a descendant of the class, which is uniquely identified wird the specified baseClass path. The base class path or the referenced class path may contain alias identifiers. If alias identifiers are present, the method tries to load the externaly referenced document. If a referenced document is loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_ExternalReferenceDocumentExtensions_ClassIsDerivedFrom">ClassIsDerivedFrom(CAEXDocument, String, String)</a></td><td>
Determines, if the class, specified with the given class path is directly or indirectly (across multiple generations) a descendant of the class, which is uniquely identified with the specified baseClass path. The base class path or the referenced class path may contain alias identifiers. If alias identifiers are present, the method tries to load the externally referenced document. If a referenced document is loaded, it is visible in the <a href="P_CAEX_ClassModel_CAEXDocument_ReferencedDocuments">ReferencedDocuments</a> enumeration. This method uses the document tables for a fast identification of classes using the caex path</td></tr></table>&nbsp;
<a href="#externalreferencedocumentextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />