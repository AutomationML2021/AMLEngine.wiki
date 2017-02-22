# BasicExtensions.GetParent Method 
 

Enables every CAEXBasicObject to get its parent object as a CAEX_ClassModel class. You must cast the result in your own code.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXBasicObject GetParent(
	this CAEXBasicObject obj
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetParent ( 
	obj As CAEXBasicObject
) As CAEXBasicObject
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static CAEXBasicObject^ GetParent(
	CAEXBasicObject^ obj
)
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public static CAEXBasicObject GetParent(
	CAEXBasicObject obj
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEX_ClassModel.CAEXBasicObject</a><br />This object's parent will be returned</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />The parent AML object (regarding to the AML-XML hierarchie)

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>node</td></tr><tr><td>XmlException</td><td>The object has no parent</td></tr></table>

## See Also


#### Reference
<a href="T_AMLEngineExtensions_BasicExtensions">BasicExtensions Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />