# AutomationMLClipboard Class
 

Class AutomationMLClipboard provides Method to copy and paste caex nodes. With the provided methods it is possible, to exchange caex nodes between different documents or even between different applications.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;AMLEngineExtensions.AutomationMLClipboard<br />
**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static class AutomationMLClipboard
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class AutomationMLClipboard
```

**C++**<br />
``` C++
[ExtensionAttribute]
public ref class AutomationMLClipboard abstract sealed
```

**J#**<br />
``` J#
/** @attribute ExtensionAttribute */
public final class AutomationMLClipboard
```

The AutomationMLClipboard type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard</a></td><td>
Copies the XML node's outer xml text to the clipboard. The Data format string is set to "CAEX".</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_AMLEngineExtensions_AutomationMLClipboard_PasteFromClipboard">PasteFromClipboard</a></td><td>
Pastes from clipboard creates a new CAEXObject from data, which is found in the clipboard, if the data format string is "CAEX" <a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard(CAEXBasicObject)</a>. The caex object is created in it's own xml document. For insertion in a document structure, it has to be imported in the caex document first.</td></tr></table>&nbsp;
<a href="#automationmlclipboard-class">Back to Top</a>

## See Also


#### Reference
<a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />