# CAEXFileType.PathHashList Property 
 

**Note: This API is now obsolete.**

A list of all CAEX object classes in the whole document, providing the pair "Path" and <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>. This was the basis for the fast search methods <a href="M_CAEX_ClassModel_CAEXFileType_FindFastByPath">FindFastByPath(String, Boolean)</a> until Version 2.1 of the AMLEngine. The update of this list is done calling the method <a href="M_CAEX_ClassModel_CAEXFileType_UpdateCAEXObjectHashListsFastWithoutValidation">UpdateCAEXObjectHashListsFastWithoutValidation()</a> this is not done automatically! 

## Remarks
This PathHashList is not used for fast search methods anymore. The Fast Search is based on the new <a href="P_CAEX_ClassModel_Validation_CAEXTables_PathTable">PathTable</a> which contains the XMLElements and not the CAEXWrappers around the XmlElements. It is still possible to use this Property, it will be rebuild from the PathTable but creates additional overhead to build and store the CAEXWrappers around the XmlElements.

#### Property Value
Type: Dictionary(String, <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>)<br />The path hash list.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute]
public Dictionary<string, CAEXObject> PathHashList { get; }
```

**VB**<br />
``` VB
<ObsoleteAttribute>
Public ReadOnly Property PathHashList As Dictionary(Of String, CAEXObject)
	Get
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute]
property Dictionary<String^, CAEXObject^>^ PathHashList {
	Dictionary<String^, CAEXObject^>^ get ();
}
```

**J#**<br />
``` J#
/** @property */
/** @attribute ObsoleteAttribute */
public Dictionary<String, CAEXObject> get_PathHashList()

```


#### Property Value
Type: Dictionary(String, <a href="T_CAEX_ClassModel_CAEXObject">CAEXObject</a>)

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />