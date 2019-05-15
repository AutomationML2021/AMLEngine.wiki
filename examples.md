# Basic examples

These code examples show basic principles for AutomationML Application Development using the AMLEngine.



### Basic Examples
&nbsp;<ol><li id="Loading">
Loading a Document


**C#**<br />

```c#
// using CAEX_ClassModel;

var document = CAEXDocument.LoadFromFile ("myFile.aml");
```
</li><li id="Saving">
Saving a Document


**C#**<br />
```c#
// using CAEX_ClassModel;

CAEXDocument.SaveToFile ("myFile.aml", true);
```
</li><li id="BrowseExample">
Traversing a Document with the <a href="P_CAEX_ClassModel_CAEXDocument_CAEXFile">CAEXFile</a>.


**C#**<br />
```c#
// using CAEX_ClassModel;

var document = CAEXDocument.LoadFromFile("myFile.aml");

// browse the Instance Hierarchies in the file
foreach (var instanceHierary in document.CaexFile.InstanceHierarchies())
{
    // browse all InternalElements deep and import the internal Elements to your system
    foreach (var internalElement in instanceHierarchy.Descendants (typeof(InternalElementType)) )
    {
        // ToDo: import internal Element
    }
}
```
</li><li>
Validating a Document


**C#**<br />
``` c#
// using CAEX_ClassModel;

CEXDocument document = CAEXDocument.LoadFromFile (filepath);

// update the tables
document.Tables.UpdateAllTables();

// validate all elements (needs an updated Element Registry)
foreach ( var isValidated in document.ValidateAll())
{
    // check for the GenerateUniqueIDForDoubles - Option to repair
    if (isValidated.AvailableRepairOptions.HasFlag (RepairTypeEnum.GenerateUniqueIDForDoubles))
    {
        bool isRepaired = document.Repair (isValidated, RepairTypeEnum.GenerateUniqueIDForDoubles);

        if (isRepaired)
        {
            // ToDo: display isValidated.RepairResult
        }
    }
}
```
</li><li id="RoleRef">
Accessing all InternalElement which have References to a specific RoleClass using: <a href="M_CAEX_ClassModel_Validation_CAEXTables_RegisteredReferences">RegisteredReferences</a>


**C#**<br />
``` c#
// using CAEX_ClassModel;

CAEXDocument document = CAEXDocument.LoadFromFile (filepath);

// update the tables
document.Tables.UpdateAllTables();

// use the RoleClass-Path as Key
string myRolePath = "MyRoleClassLib/MyRole";

// get the RoleClass from the PathTable
RoleClassType myRole = document.Tables.PathTable.CaexElement (myRolePath) as RoleClassType;

if (myRole != null)
{
    // get the RegisteredReferences
    foreach ( var roleReference in document.Tables.RegisteredReferences(myRole))
    {
        var parent = roleReference.GetParent ();
        if (parent is InternalElementType)
        {
            // this internal Element has a RoleReference to the Role "MyRoleClassLib/MyRole".
            // the Role Reference is a RoleRequirement or a SupportedRoleClass
        }
    }
}
```
</li><li>
Accessing all InternalElement - References to a specific RoleClass and its Specializations


**C#**<br />
``` c#
// using CAEX_ClassModel;
// using System.Linq;

// loading the document
CAEXDocument document = CAEXDocument.LoadFromFile (filepath);

// update the tables
document.Tables.UpdateAllTables();

// use the RoleClass-Path
string myRolePath = "MyRoleClassLib/MyRole";

// find the keys for the Specializations. Look at all keys, that start with 'myRolePath'
var keys = document.Tables.PathRefTable.Keys.Where (key => key.StartsWith (myRolePath));

foreach ( var key in keys )
{
    // get Elements from the PathRefTable for each found key
    foreach (var reference in document.Tables.PathRefTable.CaexElements(key))
    {
        var parent = roleReference.GetParent ();
        if (parent is InternalElementType)
        {
            // this internal Element has a RoleReference to the Role "MyRoleClassLib/MyRole" or to one of the
            // derived roles. The Role Reference is a RoleRequirement or a SupportedRoleClass
        }
    }
}
```
</li></ol>&nbsp;
