# SpecificExtensions.AppendCorrect Method 
 

Append done right.... takes care of the position in the aml file

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static InstanceHierarchyType AppendCorrect(
	this CAEXFileType.MemberElement_InstanceHierarchy instanceHierarchy
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AppendCorrect ( 
	instanceHierarchy As CAEXFileType.MemberElement_InstanceHierarchy
) As InstanceHierarchyType
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static InstanceHierarchyType^ AppendCorrect(
	CAEXFileType.MemberElement_InstanceHierarchy^ instanceHierarchy
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static InstanceHierarchyType AppendCorrect(
	CAEXFileType.MemberElement_InstanceHierarchy instanceHierarchy
)
```


#### Parameters
&nbsp;<dl><dt>instanceHierarchy</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_InstanceHierarchy">CAEX_ClassModel.CAEXFileType.MemberElement_InstanceHierarchy</a><br />Same access facade as for the old Append()</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_InstanceHierarchyType">InstanceHierarchyType</a><br />the new instance hierarchie

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXFileType_MemberElement_InstanceHierarchy">CAEXFileType.MemberElement_InstanceHierarchy</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_SpecificExtensions">SpecificExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />