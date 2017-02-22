# CAEXPathBuilder Methods
 

The <a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_AliasFromReference">AliasFromReference</a></td><td>
gets the Alias Name from a reference. If the Reference is not a reference with an alias, the return value is string.Empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_CAEXPath_1">CAEXPath(IEnumerable(XmlElement))</a></td><td>
Builds the Reference-Path which includes all Names of CAEXObjects in the given list of elements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_CAEXPath">CAEXPath(IEnumerable(CAEXObject))</a></td><td>
Builds the Reference-Path which includes all Names of CAEXObjects in the given list of elements</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_InternalLinkReferencePath">InternalLinkReferencePath</a></td><td>
Builds the reference Path for an Interface-Reference in an InternalLink</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_IsObjectReferenceWithAlias">IsObjectReferenceWithAlias</a></td><td>
Determines whether the specified AutomationML class path is</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_IsReferenceWithAlias">IsReferenceWithAlias</a></td><td>
Determines whether the specified reference is defined with an alias separator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_PathPart">PathPart</a></td><td>
Builds the Path Part for any CAEXObject, which may be part of a CAEX Path. The Path Part is build from the object Names and the Part - Syntax, according to chapter 2.8 of the CAEX guide: If defined separators are potentially a valid part of object names, the following syntax shall be used: all path elements shall be separated by square brackets “[“ name “]”. This allows for using the original names and the defined separators at the same time. If the conflict case arises that the described brackets are part of object names, the brackets in the object name shall be escaped by means of common XML escape-sequences. If a name contains any Path part - Separator like '[' or ]' this character will be escaped with '\'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_PathPartObjectNames">PathPartObjectNames</a></td><td>
Returns the Path Part object names of a caex Path. If any object name contains a path separator character the path part is enclosed in square brackets '[', ']'. The square brackets are removed from the object name in the returned result (default behavior). If keepPathPartBrackets is set to true, square brackets are not removed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_PathPartObjectNamesWithSeparator">PathPartObjectNamesWithSeparator</a></td><td>
Returns the Path Part object names of a caex Path with the Separator Char at the Names End</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_PathPartSeparator_1">PathPartSeparator(XmlNode)</a></td><td>
Returns th Path part separator for an element, which should be put before that element in a Path</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CAEX_ClassModel_CAEXPathBuilder_PathPartSeparator">PathPartSeparator(CAEXObject)</a></td><td>
Returns th Path part separator for an element, which should be put before that element in a Path</td></tr></table>&nbsp;
<a href="#caexpathbuilder-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXPathBuilder">CAEXPathBuilder Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />