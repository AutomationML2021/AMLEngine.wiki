# CaexObjectComparer.RoleClassEquals Method 
 

Compare the CAEXPath(), the Attribute- and Interface-Definitions of two RoleClass Objects

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CaexObjectComparerResult RoleClassEquals(
	this RoleFamilyType roleClass,
	RoleFamilyType compareWith,
	bool UseDictionary
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RoleClassEquals ( 
	roleClass As RoleFamilyType,
	compareWith As RoleFamilyType,
	UseDictionary As Boolean
) As CaexObjectComparerResult
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CaexObjectComparerResult RoleClassEquals(
	RoleFamilyType^ roleClass, 
	RoleFamilyType^ compareWith, 
	bool UseDictionary
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CaexObjectComparerResult RoleClassEquals(
	RoleFamilyType roleClass,
	RoleFamilyType compareWith,
	boolean UseDictionary
)
```


#### Parameters
&nbsp;<dl><dt>roleClass</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleFamilyType">CAEX_ClassModel.RoleFamilyType</a><br />Original RoleClass Object</dd><dt>compareWith</dt><dd>Type: <a href="T_CAEX_ClassModel_RoleFamilyType">CAEX_ClassModel.RoleFamilyType</a><br />Object for Comparison with Original</dd><dt>UseDictionary</dt><dd>Type: System.Boolean<br />true, if the Result should be saved in a dictionary for later evaluation</dd></dl>

#### Return Value
Type: <a href="T_AMLEngineExtensions_CaexObjectComparerResult">CaexObjectComparerResult</a><br />CaexObjectComparerResult.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_RoleFamilyType">RoleFamilyType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_CaexObjectComparer">CaexObjectComparer Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />