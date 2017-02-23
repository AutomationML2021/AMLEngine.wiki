# Getting started


Before you begin:





## Get the AMLEngine DLLs

There are various sources to get the required dlls for the AutomationML Engine.
&nbsp;<ul><li>
For the latest official release of the AMLEngine including additional sources like a short tutorial and some example solutions <a href="https://www.AutomationML.org" title="go to AutomationML">go to AutomationML.</a></li><li>
For the latest committed build and a direct installation of the AMLEngine in your solution <a href="https://www.nuget.org/packages/AMLEngine/" title="go to nuget">go to nuget.</a> To install AMLEngine, run the following command in the Package Manager Console: Install-Package AMLEngine</li><li>
The AMLEngine resources and the version history of the Engine is also available from the projects website <a href="https://github.com/AutomationML" title="go to GitHub">on GitHub.</a></li></ul>

## Step by step
&nbsp;<ol><li>
Include references to the AMLEngine DLLs in your project.</li><li>
Create a CAEXDocument (a new empty document or from an existing source)
&nbsp;<ul><li><a href="M_CAEX_ClassModel_CAEXDocument_New_CAEXDocument">New_CAEXDocument</a>.</li><li><a href="M_CAEX_ClassModel_CAEXDocument_LoadFromFile">LoadFromFile</a>.


See code example: <a href="examples#Loading">Loading a document</a></li></ul></li><li>
Read Data from the CAEXDocument.


Start wit the CAEXFile-Root object to browse the content of the file: <a href="P_CAEX_ClassModel_CAEXDocument_CAEXFile">CAEXFile</a>


See code example: <a href="examples#BrowseExample">Traversing a Document with the CaexFile</a></li><li>
Write Data to the CAEXDocument.


Select the CAEXElement which you want to change. Use a method to insert a new child element, for example: <a href="M_CAEX_ClassModel_InstanceHierarchyType_New_InternalElement">New_InternalElement</a>.</li><li>
Save Changes of the CAEXDocument to a file with: <a href="M_CAEX_ClassModel_CAEXDocument_SaveToFile">SaveToFile</a>.


See code example: <a href="examples#Saving">Saving a Document</a></li></ol>

## See Also


#### Other Resources
<a href="examples">Code examples</a><br />