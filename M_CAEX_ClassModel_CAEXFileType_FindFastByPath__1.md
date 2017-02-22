# CAEXFileType.FindFastByPath(*T*) Method (String, Boolean)
 

Performs a document wide fast search and returns a CaexWrapper of the specified Parameter Type for the Object given by its Path, e.g. "plant/unit" or "GUID:Interface" If the actual Tables don't contain any Object, the <a href="M_CAEX_ClassModel_Validation_CAEXTables_UpdateAllTables">UpdateAllTables(Boolean)</a> method is called. If you have made unregistered changes to the document, the update method should be called explicit to ensure, that all Objects in the current Caex Document are registered.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public T FindFastByPath<T>(
	string Path,
	bool includeExternals = false
)
where T : CAEXObject

```

**VB**<br />
``` VB
Public Function FindFastByPath(Of T As CAEXObject) ( 
	Path As String,
	Optional includeExternals As Boolean = false
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : CAEXObject
T FindFastByPath(
	String^ Path, 
	bool includeExternals = false
)
```

**J#**<br />
``` J#

```


#### Parameters
&nbsp;<dl><dt>Path</dt><dd>Type: System.String<br />the path of the object which is subject of the search</dd><dt>includeExternals (Optional)</dt><dd>Type: System.Boolean<br />new optional parameter to enable this methods (default=`false`), to search in referenced documents also. Referenced Documents can only be considered, if they are loaded via the ExternalReference. <a href="M_CAEX_ClassModel_ExternalReferenceType_LoadOrGetReferencedDocument">LoadOrGetReferencedDocument()</a></dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CAEX_ClassModel.CAEXFileType.FindFastByPath``1(System.String,System.Boolean)"\]</dd></dl>

#### Return Value
Type: *T*<br />a typed wrapper for the found CAEXObject or null if not found

## See Also


#### Reference
<a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType Class</a><br /><a href="Overload_CAEX_ClassModel_CAEXFileType_FindFastByPath">FindFastByPath Overload</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />