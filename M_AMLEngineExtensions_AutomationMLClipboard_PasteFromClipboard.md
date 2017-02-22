# AutomationMLClipboard.PasteFromClipboard Method 
 

Pastes from clipboard creates a new CAEXObject from data, which is found in the clipboard, if the data format string is "CAEX" <a href="M_AMLEngineExtensions_AutomationMLClipboard_CopyToClipboard">CopyToClipboard(CAEXBasicObject)</a>. The caex object is created in it's own xml document. For insertion in a document structure, it has to be imported in the caex document first.

**Namespace:**&nbsp;<a href="N_AMLEngineExtensions">AMLEngineExtensions</a><br />**Assembly:**&nbsp;AMLEngineExtensions (in AMLEngineExtensions.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public static CAEXBasicObject PasteFromClipboard()
```

**VB**<br />
``` VB
Public Shared Function PasteFromClipboard As CAEXBasicObject
```

**C++**<br />
``` C++
public:
static CAEXBasicObject^ PasteFromClipboard()
```

**J#**<br />
``` J#
public static CAEXBasicObject PasteFromClipboard()
```


#### Return Value
Type: <a href="T_CAEX_ClassModel_CAEXBasicObject">CAEXBasicObject</a><br />CAEXBasicObject if clipboard contains CAEX-Data; `null` otherwise.

## See Also


#### Reference
<a href="T_AMLEngineExtensions_AutomationMLClipboard">AutomationMLClipboard Class</a><br /><a href="N_AMLEngineExtensions">AMLEngineExtensions Namespace</a><br />